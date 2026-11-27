<script setup lang="ts">
import {
  Bell,
  Box,
  DocumentChecked,
  Lock,
  User,
} from '@element-plus/icons-vue'
import {
  computed,
  onMounted,
  reactive,
  ref,
} from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ElMessage, type FormInstance, type FormRules } from 'element-plus'
import { getApiErrorMessage } from '@/api/http'
import GlassCard from '@/components/GlassCard.vue'
import GlassInput from '@/components/GlassInput.vue'
import LiquidButton from '@/components/LiquidButton.vue'
import { useAuthStore } from '@/stores/auth'

const route = useRoute()
const router = useRouter()
const auth = useAuthStore()
const formRef = ref<FormInstance>()
const form = reactive({
  username: '',
  password: '',
})
const rules: FormRules = {
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
  ],
  password: [
    { required: true, message: '请输入密码', trigger: 'blur' },
  ],
}
const expired = computed(() => route.query.expired === '1')

async function submit(): Promise<void> {
  if (!form.username.trim()) {
    ElMessage.warning('请输入用户名')
    return
  }
  if (!form.password) {
    ElMessage.warning('请输入密码')
    return
  }
  const valid = await formRef.value?.validate().catch(() => false)
  if (!valid) {
    return
  }
  try {
    await auth.login(form.username.trim(), form.password)
    const redirect = typeof route.query.redirect === 'string'
      && route.query.redirect.startsWith('/')
      ? route.query.redirect
      : '/dashboard'
    ElMessage.success('登录成功')
    await router.replace(redirect)
  } catch (error) {
    ElMessage.error(getApiErrorMessage(error, '登录失败，请检查账号和密码'))
  }
}

onMounted(() => {
  if (auth.isAuthenticated) {
    void router.replace('/dashboard')
  }
})
</script>

<template>
  <main class="login-page">
    <section class="login-story" aria-labelledby="login-story-title">
      <div class="login-story__brand">
        <span aria-hidden="true"><Box /></span>
        <strong>资产借还</strong>
      </div>
      <div class="login-story__content">
        <p class="eyebrow">EQUIPMENT DESK</p>
        <h1 id="login-story-title">
          让每一次设备交接
          <br>
          都有迹可循
        </h1>
        <p class="intro">
          从申请、审批到实际借出与归还，统一管理公司设备，
          状态清楚，记录完整。
        </p>
        <GlassCard class="login-story__features">
          <ul>
            <li>
              <span aria-hidden="true"><DocumentChecked /></span>
              <div>
                <strong>清晰的审批流程</strong>
                <p>申请状态与资产预留始终一致</p>
              </div>
            </li>
            <li>
              <span aria-hidden="true"><Bell /></span>
              <div>
                <strong>及时站内提醒</strong>
                <p>管理员在线时实时收到新申请</p>
              </div>
            </li>
          </ul>
        </GlassCard>
      </div>
      <p class="login-story__foot">内部使用 · 请妥善保管账号信息</p>
    </section>

    <section class="login-panel" aria-labelledby="login-title">
      <GlassCard class="login-card" material="frosted">
        <header>
          <p class="eyebrow">WELCOME BACK</p>
          <h2 id="login-title">登录设备管理平台</h2>
          <p>使用公司分配的账号继续</p>
        </header>

        <el-alert
          v-if="expired"
          title="登录状态已过期，请重新登录"
          type="warning"
          :closable="false"
          show-icon
          class="expired-alert"
        />

        <el-form
          ref="formRef"
          :model="form"
          :rules="rules"
          label-position="top"
          size="large"
          @submit.prevent="submit"
        >
          <el-form-item label="用户名" prop="username">
            <GlassInput
              v-model="form.username"
              :prefix-icon="User"
              autocomplete="username"
              placeholder="请输入用户名"
              autofocus
            />
          </el-form-item>
          <el-form-item label="密码" prop="password">
            <GlassInput
              v-model="form.password"
              :prefix-icon="Lock"
              type="password"
              autocomplete="current-password"
              placeholder="请输入密码"
              show-password
            />
          </el-form-item>
          <LiquidButton
            class="login-button"
            variant="primary"
            native-type="submit"
            :loading="auth.loading"
          >
            登录
          </LiquidButton>
        </el-form>

        <p class="help-note">
          忘记密码请联系管理员重置。
        </p>
      </GlassCard>
    </section>
  </main>
</template>

<style scoped>
.login-page {
  display: grid;
  min-height: 100dvh;
  background: #f8fafc;
  grid-template-columns: minmax(420px, 1.05fr) minmax(440px, 0.95fr);
}

.login-story {
  --story-muted: #4c5b6b;
  position: relative;
  isolation: isolate;
  display: flex;
  min-height: 100dvh;
  flex-direction: column;
  padding: 36px clamp(40px, 6vw, 88px);
  overflow: hidden;
  color: var(--lg-ink);
  background:
    radial-gradient(ellipse at 8% 12%, rgb(255 255 255 / 84%), transparent 66%),
    linear-gradient(145deg, #f0f2f5, #e5e9f0);
}

.login-story::before,
.login-story::after {
  position: absolute;
  z-index: -1;
  pointer-events: none;
  border-radius: 50%;
  border: 1px solid rgb(255 255 255 / 74%);
  background: linear-gradient(150deg, rgb(255 255 255 / 48%), transparent 46%, rgb(125 148 168 / 9%));
  box-shadow: inset 0 2px 4px rgb(255 255 255 / 78%), 0 10px 30px rgb(77 98 118 / 7%);
  transform: rotate(-29deg);
  content: '';
}

.login-story::before {
  width: 115%;
  height: 40%;
  right: -48%;
  top: -20%;
}

.login-story::after {
  width: 115%;
  height: 45%;
  right: -44%;
  bottom: -24%;
}

.login-story__brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 17px;
  letter-spacing: 0.03em;
}

.login-story__brand span {
  display: grid;
  width: 38px;
  height: 38px;
  place-items: center;
  color: var(--lg-action);
  background: linear-gradient(150deg, rgb(255 255 255 / 88%), rgb(208 221 231 / 65%));
  border: 1px solid var(--lg-rim);
  border-bottom-color: var(--lg-rim-bottom);
  box-shadow: var(--lg-rest);
  border-radius: 11px;
  font-size: 21px;
}

.login-story__content {
  width: min(570px, 100%);
  margin: auto 0;
  padding: 56px 0;
}

.eyebrow {
  margin: 0 0 14px;
  color: #7da7f9;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.18em;
}

.login-story .eyebrow {
  color: var(--lg-action);
}

.login-story h1 {
  margin: 0;
  font-size: clamp(38px, 5vw, 64px);
  font-weight: 700;
  letter-spacing: -0.045em;
  line-height: 1.13;
}

.intro {
  max-width: 500px;
  margin: 24px 0 34px;
  color: var(--story-muted);
  font-size: 16px;
  line-height: 1.8;
}

.login-story__features {
  max-width: 460px;
}

.login-story__features ul {
  margin: 0;
  padding: 0;
  list-style: none;
}

.login-story__features li {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 15px 20px;
}

.login-story__features li + li {
  border-top: 1px solid rgb(105 125 145 / 15%);
}

.login-story__features li > span {
  display: grid;
  width: 36px;
  height: 36px;
  flex: none;
  place-items: center;
  color: var(--lg-action);
  background: linear-gradient(145deg, rgb(255 255 255 / 82%), rgb(204 219 231 / 50%));
  box-shadow: inset 0 1px 0 white, 0 2px 6px rgb(45 66 84 / 8%);
  border-radius: 10px;
  font-size: 18px;
}

.login-story__features strong {
  font-size: 14px;
}

.login-story__features p {
  margin: 3px 0 0;
  color: var(--story-muted);
  font-size: 12px;
}

.login-story__foot {
  margin: 0;
  color: var(--story-muted);
  font-size: 12px;
}

.login-panel {
  display: grid;
  min-height: 100dvh;
  padding: 32px;
  place-items: center;
}

.login-card {
  width: min(420px, 100%);
  padding: 36px;
}

.login-card header {
  margin-bottom: 26px;
}

.login-card h2 {
  margin: 0;
  color: var(--color-text);
  font-size: 26px;
  letter-spacing: -0.025em;
}

.login-card header > p:last-child {
  margin: 8px 0 0;
  color: var(--color-text-muted);
  font-size: 14px;
}

.expired-alert {
  margin-bottom: 20px;
}

.login-button {
  width: 100%;
  min-height: 46px;
  margin-top: 4px;
}

.help-note {
  margin: 20px 0 0;
  color: var(--color-text-muted);
  text-align: center;
  font-size: 12px;
}

@media (max-width: 900px) {
  .login-page {
    grid-template-columns: 1fr;
  }

  .login-story {
    min-height: auto;
    padding: 24px 22px 30px;
  }

  .login-story__content {
    padding: 48px 0 20px;
  }

  .login-story h1 {
    font-size: clamp(32px, 8.2vw, 46px);
  }

  .intro {
    margin-bottom: 0;
  }

  .login-story__features,
  .login-story__foot {
    display: none;
  }

  .login-panel {
    min-height: auto;
    padding: 24px 16px 40px;
  }

  .login-card {
    padding: 26px 22px;
  }
}
</style>
