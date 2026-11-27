<script setup lang="ts">
import {
  Box,
  Calendar,
  Checked,
  Clock,
  Document,
  Right,
  Warning,
} from '@element-plus/icons-vue'
import { computed, onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import { applicationsApi, assetsApi, loansApi } from '@/api'
import { getApiErrorMessage } from '@/api/http'
import GlassCard from '@/components/GlassCard.vue'
import LiquidButton from '@/components/LiquidButton.vue'
import MetricCard from '@/components/MetricCard.vue'
import PageHeader from '@/components/PageHeader.vue'
import StatusBadge from '@/components/StatusBadge.vue'
import { useAuthStore } from '@/stores/auth'
import { useNotificationsStore } from '@/stores/notifications'
import type { BorrowApplication, BorrowLoan } from '@/types/api'
import { formatDateTime } from '@/utils/format'
import { ElMessage } from 'element-plus'

const auth = useAuthStore()
const notifications = useNotificationsStore()
const router = useRouter()
const loading = ref(true)
const numbers = ref({
  availableAssets: 0,
  pendingApplications: 0,
  approvedApplications: 0,
  activeLoans: 0,
  overdueLoans: 0,
  returnedLoans: 0,
})
const recentApplications = ref<BorrowApplication[]>([])
const recentLoans = ref<BorrowLoan[]>([])

const greeting = computed(() => {
  const hour = new Date().getHours()
  if (hour < 6) return '夜深了'
  if (hour < 12) return '上午好'
  if (hour < 18) return '下午好'
  return '晚上好'
})

const summary = computed(() => {
  if (auth.isAdmin) {
    return `${numbers.value.pendingApplications} 笔待审批，${numbers.value.overdueLoans} 笔已逾期`
  }
  return `你有 ${numbers.value.pendingApplications} 笔待审批申请，${numbers.value.activeLoans} 件设备尚未归还`
})

async function load(): Promise<void> {
  loading.value = true
  try {
    const [
      available,
      pending,
      approved,
      active,
      overdue,
      returned,
      recentApps,
      loans,
    ] = await Promise.all([
      assetsApi.list({ page: 1, pageSize: 1, status: 'AVAILABLE' }),
      applicationsApi.list({ page: 1, pageSize: 1, status: 'PENDING' }),
      applicationsApi.list({ page: 1, pageSize: 1, status: 'APPROVED' }),
      loansApi.list({ page: 1, pageSize: 1, view: 'active' }),
      loansApi.list({
        page: 1,
        pageSize: 1,
        view: 'active',
        overdueOnly: true,
      }),
      loansApi.list({ page: 1, pageSize: 1, view: 'returned' }),
      applicationsApi.list({ page: 1, pageSize: 5 }),
      loansApi.list({ page: 1, pageSize: 5, view: 'active' }),
    ])
    numbers.value = {
      availableAssets: available.total,
      pendingApplications: pending.total,
      approvedApplications: approved.total,
      activeLoans: active.total,
      overdueLoans: overdue.total,
      returnedLoans: returned.total,
    }
    recentApplications.value = recentApps.items
    recentLoans.value = loans.items
    void notifications.refreshCounts()
  } catch (error) {
    ElMessage.error(getApiErrorMessage(error, '工作台数据加载失败'))
  } finally {
    loading.value = false
  }
}

function go(path: string): void {
  void router.push(path)
}

onMounted(load)
</script>

<template>
  <div class="page-stack">
    <GlassCard class="dashboard-greeting">
      <PageHeader
        class="dashboard-greeting__header"
        :title="`${greeting}，${auth.user?.fullName ?? ''}`"
        :description="summary"
      >
        <template #actions>
          <LiquidButton :loading="loading" @click="load">
            <el-icon v-if="!loading" aria-hidden="true"><Calendar /></el-icon>
            刷新数据
          </LiquidButton>
          <LiquidButton v-if="auth.isAdmin" variant="primary" @click="go('/applications?status=PENDING')">
            <el-icon aria-hidden="true"><Document /></el-icon>
            处理待审批
          </LiquidButton>
          <LiquidButton v-else variant="primary" @click="go('/assets')">
            <el-icon aria-hidden="true"><Box /></el-icon>
            申请借用
          </LiquidButton>
        </template>
      </PageHeader>
    </GlassCard>

    <section class="metric-grid" :aria-busy="loading">
      <MetricCard
        label="可借资产"
        :value="numbers.availableAssets"
        hint="当前可提交申请的设备"
        tone="green"
      >
        <template #icon><Box /></template>
      </MetricCard>
      <MetricCard
        label="待审批"
        :value="numbers.pendingApplications"
        hint="等待管理员处理的申请"
        tone="orange"
      >
        <template #icon><Clock /></template>
      </MetricCard>
      <MetricCard
        label="当前借出"
        :value="numbers.activeLoans"
        hint="尚未登记归还的设备"
      >
        <template #icon><Checked /></template>
      </MetricCard>
      <MetricCard
        label="已逾期"
        :value="numbers.overdueLoans"
        hint="超过预计归还时间的设备"
        tone="red"
      >
        <template #icon><Warning /></template>
      </MetricCard>
    </section>

    <GlassCard
      v-if="auth.isAdmin"
      class="workflow-strip"
      role="region"
      aria-labelledby="workflow-title"
    >
      <div>
        <h2 id="workflow-title">流程提醒</h2>
        <p><strong>{{ numbers.approvedApplications }}</strong> 笔申请等待实际交接</p>
      </div>
      <LiquidButton variant="primary" @click="go('/applications?status=APPROVED')">
        查看待交接
        <el-icon class="workflow-strip__arrow" aria-hidden="true"><Right /></el-icon>
      </LiquidButton>
    </GlassCard>

    <div class="dashboard-columns">
      <GlassCard
        class="recent-applications"
        material="frosted"
        role="region"
        aria-labelledby="recent-applications-title"
      >
        <div class="panel-heading">
          <div>
            <h2 id="recent-applications-title">最近申请</h2>
            <p>{{ auth.isAdmin ? '团队最新借用需求' : '你的申请处理进度' }}</p>
          </div>
          <LiquidButton class="recent-applications__all" @click="go('/applications')">
            全部申请
          </LiquidButton>
        </div>
        <div v-loading="loading" class="activity-list" :aria-busy="loading">
          <button
            v-for="application in recentApplications"
            :key="application.id"
            class="activity-row"
            type="button"
            @click="go(`/applications?focus=${application.id}`)"
          >
            <span class="activity-row__icon" aria-hidden="true"><Document /></span>
            <span class="activity-row__copy">
              <strong>{{ application.asset?.name ?? '借用申请' }}</strong>
              <small>
                {{ auth.isAdmin ? application.applicant?.fullName : application.applicationNo }}
                · {{ formatDateTime(application.submittedAt) }}
              </small>
            </span>
            <StatusBadge :status="application.status" kind="application" />
          </button>
          <el-empty
            v-if="!loading && !recentApplications.length"
            description="暂无申请记录"
            :image-size="80"
          />
        </div>
      </GlassCard>

      <GlassCard
        class="current-loans"
        material="frosted"
        role="region"
        aria-labelledby="current-loans-title"
      >
        <div class="panel-heading">
          <div>
            <h2 id="current-loans-title">{{ auth.isAdmin ? '当前借用' : '我的设备' }}</h2>
            <p>{{ auth.isAdmin ? '尚未归还的设备' : '你当前还未归还的设备' }}</p>
          </div>
          <LiquidButton class="current-loans__all" @click="go('/loans')">
            查看借还
          </LiquidButton>
        </div>
        <div v-loading="loading" class="activity-list" :aria-busy="loading">
          <button
            v-for="loan in recentLoans"
            :key="loan.id"
            class="activity-row"
            type="button"
            @click="go(`/loans?focus=${loan.id}`)"
          >
            <span class="activity-row__icon activity-row__icon--green" aria-hidden="true"><Box /></span>
            <span class="activity-row__copy">
              <strong>{{ loan.application.asset.name }}</strong>
              <small>
                {{ loan.application.applicant.fullName }}
                · <time :datetime="loan.expectedReturnAt">{{ formatDateTime(loan.expectedReturnAt) }}</time> 应还
              </small>
            </span>
            <el-tag
              :type="new Date(loan.expectedReturnAt) < new Date() ? 'danger' : 'primary'"
              effect="light"
              round
            >
              {{ new Date(loan.expectedReturnAt) < new Date() ? '已逾期' : '借出中' }}
            </el-tag>
          </button>
          <el-empty
            v-if="!loading && !recentLoans.length"
            description="暂无未归还设备"
            :image-size="80"
          />
        </div>
      </GlassCard>
    </div>
  </div>
</template>

<style scoped>
.dashboard-greeting {
  padding: clamp(18px, 2.2vw, 30px);
}

.dashboard-greeting .dashboard-greeting__header {
  align-items: center;
  margin: 0;
}

.dashboard-greeting :deep(h1) {
  color: var(--lg-ink);
  overflow-wrap: anywhere;
}

.dashboard-greeting :deep(.page-header__copy p) {
  color: #526171;
  font-variant-numeric: tabular-nums;
}

.dashboard-greeting .liquid-button {
  min-width: 120px;
  padding-inline: 18px;
}

.dashboard-greeting .el-icon {
  margin-inline-end: 6px;
}

@media (max-width: 720px) {
  .dashboard-greeting .dashboard-greeting__header { align-items: stretch; }
  .dashboard-greeting .liquid-button { flex: 1 1 144px; }
}

.metric-grid {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(4, minmax(0, 1fr));
}

.workflow-strip {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 18px clamp(16px, 2vw, 24px);
}

.workflow-strip h2 {
  margin: 0;
  color: #526171;
  font-size: 13px;
  font-weight: 600;
}

.workflow-strip p {
  margin: 4px 0 0;
  color: var(--lg-ink);
  font-size: 15px;
  overflow-wrap: anywhere;
}

.workflow-strip strong {
  color: var(--lg-action);
  font-size: 26px;
  font-variant-numeric: tabular-nums;
  line-height: 1.2;
}

.workflow-strip__arrow {
  margin-inline-start: 6px;
}

.dashboard-columns {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

.panel-heading {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 12px;
}

.panel-heading h2 {
  margin: 0;
  font-size: 17px;
}

.panel-heading p {
  margin: 4px 0 0;
  color: var(--color-text-muted);
  font-size: 13px;
}

.activity-list {
  min-height: 140px;
}

.activity-row {
  display: grid;
  width: 100%;
  align-items: center;
  gap: 12px;
  padding: 13px 4px;
  color: var(--color-text);
  text-align: left;
  background: transparent;
  border: 0;
  border-bottom: 1px solid var(--color-border);
  grid-template-columns: 36px minmax(0, 1fr) auto;
}

.activity-row:last-of-type {
  border-bottom: 0;
}

.activity-row:hover .activity-row__copy strong {
  color: var(--color-primary);
}

.activity-row__icon {
  display: grid;
  width: 36px;
  height: 36px;
  place-items: center;
  color: var(--color-primary);
  background: var(--color-primary-soft);
  border-radius: 10px;
  font-size: 17px;
}

.activity-row__icon--green {
  --icon-ink: #2e6e59;
  --icon-tint: rgb(194 220 208 / 60%);
}

.activity-row__copy {
  min-width: 0;
}

.activity-row__copy strong,
.activity-row__copy small {
  display: block;
}

.activity-row__copy strong {
  overflow: hidden;
  font-size: 14px;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.activity-row__copy small {
  margin-top: 3px;
  color: var(--color-text-muted);
  font-size: 12px;
}

.recent-applications,
.current-loans {
  min-width: 0;
  padding: clamp(16px, 2vw, 22px);
}

.dashboard-columns .panel-heading {
  align-items: center;
  flex-wrap: wrap;
  margin-bottom: 16px;
}

.dashboard-columns .panel-heading p,
.dashboard-columns .activity-row__copy small {
  color: #526171;
}

.recent-applications__all,
.current-loans__all {
  padding-inline: 16px;
  color: var(--lg-action);
}

.dashboard-columns .activity-row {
  min-height: 58px;
  padding: 10px 12px;
  gap: 6px 10px;
  color: var(--lg-ink);
  border: 1px solid var(--lg-rim);
  border-radius: var(--lg-control-radius);
  background: linear-gradient(130deg, var(--lg-glass), transparent 70%), rgb(212 224 234 / 24%);
  box-shadow: inset 0 1px 0 var(--lg-rim);
  touch-action: manipulation;
  transition: transform 360ms var(--lg-spring), box-shadow 160ms ease, background-color 160ms ease;
}

.dashboard-columns .activity-row + .activity-row {
  margin-top: 8px;
}

.dashboard-columns .activity-row__icon {
  color: var(--icon-ink, var(--lg-action));
  background: linear-gradient(150deg, var(--lg-glass-dense), var(--icon-tint, rgb(193 212 228 / 60%)));
  box-shadow: inset 0 1px 0 white, 0 2px 5px rgb(28 41 58 / 8%);
}

.dashboard-columns .activity-row__icon svg {
  width: 19px;
  height: 19px;
}

.dashboard-columns .activity-row__copy {
  overflow-wrap: anywhere;
}

.dashboard-columns .activity-row__copy strong {
  white-space: normal;
}

@media (hover: hover) and (pointer: fine) {
  .dashboard-columns .activity-row:hover {
    background-color: var(--lg-glass-dense);
    box-shadow: inset 0 1px 0 white, 0 3px 10px rgb(28 41 58 / 9%);
  }
  .dashboard-columns .activity-row:hover strong {
    color: var(--lg-action);
  }
}

.dashboard-columns .activity-row:focus-visible {
  outline: 2px solid var(--lg-action);
  outline-offset: 2px;
}

.dashboard-columns .activity-row:active {
  transform: scale(.96);
  box-shadow: var(--lg-pressed);
  transition: transform 70ms ease-out, box-shadow 70ms ease-out;
}

@media (prefers-reduced-motion: reduce) {
  .dashboard-columns .activity-row:active { transform: none; }
}

@media (max-width: 1100px) {
  .metric-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 840px) {
  .dashboard-columns {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 560px) {
  .metric-grid {
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }

  .workflow-strip {
    align-items: stretch;
    flex-direction: column;
  }

  .activity-row {
    grid-template-columns: 36px minmax(0, 1fr);
  }

  .activity-row > :last-child {
    justify-self: start;
    grid-column: 2;
  }
}
</style>
