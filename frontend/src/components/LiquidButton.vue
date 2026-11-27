<script setup lang="ts">
import '@/styles/liquid.css'

interface LiquidButtonProps {
  variant?: 'primary' | 'secondary' | 'danger'
  nativeType?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  loading?: boolean
  accessibleLabel?: string
}

withDefaults(defineProps<LiquidButtonProps>(), {
  variant: 'secondary',
  nativeType: 'button',
})

defineEmits<{ click: [event: MouseEvent] }>()
</script>

<template>
  <button
    class="liquid-button relative inline-flex items-center justify-center rounded-control"
    :data-variant="variant"
    :type="nativeType"
    :disabled="disabled || loading"
    :aria-busy="loading"
    :aria-label="accessibleLabel"
    @click="$emit('click', $event)"
  >
    <span class="liquid-button__label">
      <span v-if="loading" class="liquid-button__spinner" aria-hidden="true" />
      <slot />
    </span>
  </button>
</template>

<style scoped>
.liquid-button {
  --ink: var(--lg-ink);
  --fill: var(--lg-glass);
  --sheen: rgb(255 255 255 / 56%);
  min-width: 44px;
  min-height: 44px;
  padding: 9px 28px;
  color: var(--ink);
  font-weight: 600;
  line-height: 1.4;
  background-color: var(--fill);
  background-image: linear-gradient(168deg, var(--sheen), transparent 58%);
  border: 1px solid var(--lg-rim);
  border-bottom-color: var(--lg-rim-bottom);
  box-shadow: var(--lg-rest);
  -webkit-backdrop-filter: blur(var(--lg-blur)) saturate(150%);
  backdrop-filter: blur(var(--lg-blur)) saturate(150%);
  touch-action: manipulation;
  transition: transform 360ms var(--lg-spring), box-shadow 160ms ease;
}

.liquid-button[data-variant="primary"] {
  --ink: var(--lg-action);
  --fill: rgb(186 210 230 / 65%);
}

.liquid-button[data-variant="danger"] {
  --ink: var(--lg-danger);
  --fill: rgb(248 222 223 / 70%);
}

@media (hover: hover) and (pointer: fine) {
  .liquid-button:enabled:hover {
    --sheen: rgb(255 255 255 / 78%);
    --lg-blur: 22px;
    box-shadow: var(--lg-hover);
  }
}

.liquid-button:enabled:active {
  transform: scale(.96);
  box-shadow: var(--lg-pressed);
  transition: transform 70ms ease-out, box-shadow 70ms ease-out;
}

.liquid-button:focus-visible {
  outline: 3px solid var(--lg-action);
  outline-offset: 3px;
}

.liquid-button:disabled {
  opacity: .58;
  cursor: not-allowed;
}

.liquid-button[aria-busy="true"] {
  opacity: .86;
  cursor: progress;
}

.liquid-button__label {
  position: relative;
  display: inline-flex;
  align-items: center;
}

.liquid-button__spinner {
  position: absolute;
  inset-inline-end: calc(100% + 6px);
  width: 14px;
  height: 14px;
  border: 2px solid currentColor;
  border-inline-end-color: transparent;
  border-radius: 50%;
  animation: liquid-spin .8s linear infinite;
}

@keyframes liquid-spin {
  to { transform: rotate(1turn); }
}

@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .liquid-button {
    background-color: #e7edf3;
  }
}

@media (prefers-reduced-motion: reduce) {
  .liquid-button { transition: none; }
  .liquid-button:enabled:active { transform: none; transition: none; }
  .liquid-button__spinner { animation: none; }
}
</style>
