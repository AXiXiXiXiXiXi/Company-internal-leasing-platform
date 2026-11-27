<script setup lang="ts">
import { Hide, View } from '@element-plus/icons-vue'
import type { Component } from 'vue'
import '@/styles/liquid.css'

interface GlassInputProps {
  type?: 'text' | 'password'
  prefixIcon?: Component
  autocomplete?: string
  placeholder?: string
  autofocus?: boolean
  showPassword?: boolean
}

const props = defineProps<GlassInputProps>()
const model = defineModel<string>({ required: true })
</script>

<template>
  <el-input v-model="model" v-bind="props" class="glass-input w-full">
    <template #password-icon="{ visible }">
      <button
        type="button"
        class="glass-input__toggle"
        :aria-label="visible ? '隐藏密码' : '显示密码'"
      >
        <View v-if="visible" aria-hidden="true" />
        <Hide v-else aria-hidden="true" />
      </button>
    </template>
  </el-input>
</template>

<style scoped>
.glass-input {
  --el-input-text-color: var(--lg-ink);
  --el-input-icon-color: #58697a;
  --el-input-placeholder-color: #596878;
  --field-ring: transparent;
  --field-tint: rgb(219 229 238 / 45%);
}

.glass-input :deep(.el-input__wrapper) {
  min-height: 46px;
  padding: 0 12px;
  border: 1px solid var(--lg-rim);
  border-bottom-color: var(--lg-rim-bottom);
  border-radius: var(--lg-control-radius);
  background: linear-gradient(160deg, var(--field-tint), transparent 80%), var(--lg-glass);
  box-shadow: inset 0 1px 2px rgb(43 62 81 / 10%), inset 0 -1px 0 white,
              0 2px 7px rgb(28 41 58 / 7%), 0 0 0 2px var(--field-ring);
  -webkit-backdrop-filter: blur(var(--lg-blur)) saturate(150%);
  backdrop-filter: blur(var(--lg-blur)) saturate(150%);
  transition: box-shadow 140ms ease, border-color 140ms ease;
}

@media (hover: hover) and (pointer: fine) {
  .glass-input:not(.is-disabled):hover {
    --field-tint: rgb(226 235 243 / 50%);
  }
}

.glass-input:focus-within {
  --field-ring: var(--lg-action);
}

.el-form-item.is-error .glass-input {
  --field-ring: var(--lg-danger);
}

.glass-input :deep(.el-input__inner) {
  font-size: 16px;
}

.glass-input :deep(.el-input__password) {
  width: 44px;
  height: 44px;
  margin-inline-end: -10px;
}

.glass-input__toggle {
  display: grid;
  width: 100%;
  height: 100%;
  padding: 0;
  place-items: center;
  border: 0;
  border-radius: var(--lg-control-radius);
  background: transparent;
  color: var(--el-input-icon-color);
  transition: transform 360ms var(--lg-spring);
}

.glass-input__toggle svg {
  width: 18px;
  height: 18px;
}

.glass-input__toggle:active {
  transform: scale(.96);
  box-shadow: var(--lg-pressed);
  transition-duration: 70ms;
}

.glass-input__toggle:focus-visible {
  outline: 2px solid var(--lg-action);
  outline-offset: -5px;
}

@media (prefers-reduced-motion: reduce) {
  .glass-input__toggle:active { transform: none; }
}

@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .glass-input :deep(.el-input__wrapper) { background: #eff3f6; }
}
</style>
