# 固定资产借还系统数据库设计

## 1. 设计范围与前提

数据库使用 MySQL 8.0.16 或以上版本，表结构见 [schema.sql](./schema.sql)。第一版采用“一笔申请对应一件资产”的模型，与 `AI_CONTEXT.md` 中“员工选择资产”的流程一致。若以后需要“一次申请多件资产”，应新增申请表与申请明细表的关联，不应把多条资产塞入 JSON。

所有时间字段使用 `DATETIME(6)`，由后端统一按 UTC 写入；页面展示时再转换为 `Asia/Shanghai`。业务记录不做物理删除：

- 用户停用，不删除。
- 资产维修或报废时调整状态，不删除。
- 申请驳回、取消、借出、归还都保留状态和历史。
- 外键统一使用 `ON DELETE RESTRICT`，避免误删破坏历史。

## 2. 实体关系

```mermaid
erDiagram
    USERS ||--o{ ASSETS : "创建/维护"
    USERS ||--o{ BORROW_APPLICATIONS : "提交"
    USERS ||--o{ BORROW_APPLICATIONS : "审批"
    ASSETS ||--o{ BORROW_APPLICATIONS : "被申请"
    BORROW_APPLICATIONS ||--o| BORROW_LOANS : "实际交接"
    BORROW_APPLICATIONS ||--o{ APPLICATION_EVENTS : "产生"
    USERS ||--o{ APPLICATION_EVENTS : "操作"
    USERS ||--o{ NOTIFICATIONS : "接收"
    BORROW_APPLICATIONS ||--o{ NOTIFICATIONS : "关联"
    USERS ||--o{ TODO_ITEMS : "处理"
    BORROW_APPLICATIONS ||--o{ TODO_ITEMS : "关联"

    USERS {
        bigint id PK
        varchar username UK
        varchar employee_no UK
        varchar full_name
        varchar role
        varchar password_hash
        varchar status
    }

    ASSETS {
        bigint id PK
        varchar asset_no UK
        varchar name
        varchar category
        varchar serial_no
        varchar storage_location
        varchar status
    }

    BORROW_APPLICATIONS {
        bigint id PK
        varchar application_no UK
        bigint asset_id FK
        bigint applicant_user_id FK
        datetime expected_return_at
        varchar status
        bigint active_asset_id UK
    }

    BORROW_LOANS {
        bigint id PK
        bigint application_id FK
        datetime checked_out_at
        datetime returned_at
    }
```

## 3. 表职责

| 表 | 职责 | 关键约束 |
| --- | --- | --- |
| `users` | 管理员和员工账号 | 用户名、工号唯一；角色和账号状态受约束 |
| `assets` | 资产台账 | 资产编号唯一；状态只能取预定义字符串值 |
| `borrow_applications` | 申请、审批和当前生命周期状态 | 所有状态保留；有效状态通过生成列建立唯一索引 |
| `borrow_loans` | 一次实际借出及归还 | 一笔申请最多一条借用记录；归还时间不得早于实际借出时间 |
| `application_events` | 申请状态变更历史 | 只追加，记录操作人、前后状态及时间 |
| `notifications` | 站内通知和未读状态 | 每个接收人独立保存；记录可选发送人；`dedupe_key` 防止重试造成重复提醒 |
| `todo_items` | 管理员审批、交接待办 | 持久化、可读状态、处理状态；支持幂等创建 |

`application_events` 是补充审计记录。即使申请主表保存最新状态，也仍能查询每一次审批、交接和归还动作。应用层应只通过受控的状态转换修改状态，不直接对申请表执行任意 `UPDATE`。

## 4. 状态与业务规则

申请状态：

```text
PENDING -> APPROVED -> CHECKED_OUT -> RETURNED
PENDING -> REJECTED
PENDING -> CANCELLED
```

资产状态：

```text
AVAILABLE -> RESERVED -> BORROWED -> AVAILABLE
AVAILABLE/RESERVED/BORROWED -> MAINTENANCE
任意非在借状态 -> RETIRED
```

首版不允许在资产仍处于 `RESERVED` 或 `BORROWED` 时改为维修、报废。管理员需先驳回或取消有效申请；该规则由后端事务校验。

同一资产最多一笔有效预留/未归还借用的保证由以下生成列完成：

```sql
CASE
  WHEN status IN ('APPROVED', 'CHECKED_OUT') THEN asset_id
  ELSE NULL
END
```

生成列 `active_asset_id` 有唯一索引。MySQL 唯一索引允许任意多个 `NULL`，所以历史记录不受限制；一旦同一资产存在 `APPROVED` 或 `CHECKED_OUT` 申请，第二个有效申请写入时会发生唯一键冲突。即使并发审批绕过应用层检查，数据库仍会拒绝第二笔。

`APPROVED` 表示预留，`CHECKED_OUT` 表示管理员已经实际交接。`borrow_loans` 只在确认借出时创建；只有 `returned_at` 更新后才完成归还。批准动作本身不会创建借用记录。

## 5. 事务与并发控制

所有改变资产状态的写操作必须在同一数据库事务内完成。建议固定锁顺序为“资产行 -> 申请行 -> 借用行”，以降低死锁概率。

批准申请：

1. 锁定资产行，确认资产为 `AVAILABLE`。
2. 锁定申请并确认其为 `PENDING`；申请人和当前管理员权限由后端校验。
3. 更新申请为 `APPROVED`，写入审批人、审批时间和意见。
4. 更新资产为 `RESERVED`。
5. 追加 `APPROVED` 历史事件，完成审批待办，创建交接待办。
6. 提交事务；提交成功后再通过 WebSocket 推送。

驳回申请：更新申请为 `REJECTED`，追加事件并完成审批待办；资产保持 `AVAILABLE`。

确认借出：

1. 锁定资产和申请，确认申请为 `APPROVED`、资产为 `RESERVED`。
2. 创建 `borrow_loans`，写入实际借出时间、预计归还时间和经办管理员。
3. 更新申请为 `CHECKED_OUT`，资产为 `BORROWED`。
4. 追加 `CHECKED_OUT` 事件并完成交接待办。
5. 提交事务。

登记归还：

1. 锁定资产、申请和未归还借用行，确认申请为 `CHECKED_OUT`。
2. 写入 `returned_at`、归还经办人和备注。
3. 更新申请为 `RETURNED`，资产为 `AVAILABLE`。
4. 追加 `RETURNED` 事件。
5. 提交事务。

申请表、资产表和 `borrow_loans` 均提供 `version` 字段，便于 TypeORM 使用 `@VersionColumn`。涉及资产交接的流程同时使用行锁，不能只依赖前端或“先查再改”的并发控制。

## 6. 通知和待办

提交申请时，在业务事务内完成以下写入：

- 为每个当前启用管理员创建一条通知，`dedupe_key` 例如 `APPLICATION_SUBMITTED:<application_id>:<admin_id>`。
- 为每个需要处理的管理员创建 `APPROVAL` 待办。
- 事务提交成功后，再通过 WebSocket 推送通知 ID。

实时推送不应被当成事实来源。客户端重连或重新打开网页时，必须调用 API 重新查询：

```sql
SELECT *
FROM notifications
WHERE recipient_user_id = ? AND is_read = FALSE
ORDER BY created_at ASC;

SELECT *
FROM v_pending_admin_todos
WHERE assignee_user_id = ?
ORDER BY created_at ASC;
```

通知和待办均持久化 `is_read`/`read_at`。实时通道发送失败不会丢失数据。

## 7. 常用查询

当前借用：

```sql
SELECT * FROM v_active_loans ORDER BY checked_out_at;
```

逾期借用：

```sql
SELECT
  *,
  TIMESTAMPDIFF(SECOND, expected_return_at, UTC_TIMESTAMP(6)) AS overdue_seconds
FROM v_active_loans
WHERE expected_return_at < UTC_TIMESTAMP(6)
ORDER BY expected_return_at;
```

员工自己的申请：

```sql
SELECT *
FROM borrow_applications
WHERE applicant_user_id = ?
ORDER BY submitted_at DESC;
```

历史借还：

```sql
SELECT
  a.application_no,
  asset.asset_no,
  asset.name AS asset_name,
  borrower.full_name AS borrower_name,
  l.checked_out_at,
  l.expected_return_at,
  l.returned_at
FROM borrow_loans AS l
JOIN borrow_applications AS a ON a.id = l.application_id
JOIN assets AS asset ON asset.id = a.asset_id
JOIN users AS borrower ON borrower.id = a.applicant_user_id
ORDER BY l.checked_out_at DESC;
```

完整操作轨迹：

```sql
SELECT
  e.event_type,
  e.from_status,
  e.to_status,
  actor.full_name AS actor_name,
  e.note,
  e.occurred_at
FROM application_events AS e
JOIN users AS actor ON actor.id = e.actor_user_id
WHERE e.application_id = ?
ORDER BY e.occurred_at, e.id;
```

## 8. 权限、凭据与运维

数据库角色约束只能防止写入非法角色值，不能代替后端授权。所有审批、交接、归还和资产管理接口都必须在服务端重新验证当前用户角色与账号状态。密码只保存强哈希（例如 Argon2id），禁止保存明文。首个管理员应由一次性运维命令创建，且初始密码不得写入 SQL 脚本或前端。

生产数据库只允许后端所在网络安全组或私网访问，不对公网开放 3306。备份至少包括：

- 每日全量备份，保留独立于应用服务器的副本。
- 定期恢复到隔离数据库并执行数据校验。
- 备份文件加密，数据库凭据通过密钥管理或环境注入。
- 恢复后核对用户、资产、申请、借用、通知数量及关键有效借用唯一性。

首次部署执行：

```bash
mysql --defaults-extra-file=/secure/path/client.cnf < database/schema.sql
```

不要将 `client.cnf` 或任何数据库密码提交到代码仓库。

## 9. 首版之外

二维码、盘点、维修工单、报废审批、自动催还和第二阶段原生 App 均未固化进首版表结构。通用通知类型和状态都使用字符串而不是 MySQL `ENUM`，因此后续扩展类型时不需要重建枚举定义；TypeORM 实体可使用 TypeScript `enum`/校验器表达允许值。
