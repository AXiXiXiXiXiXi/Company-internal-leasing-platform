<script setup lang="ts">
import GlassCard from './GlassCard.vue'

interface MetricCardProps {
  label: string
  value: string | number
  hint?: string
  tone?: 'blue' | 'orange' | 'green' | 'red'
}

withDefaults(defineProps<MetricCardProps>(), { hint: '', tone: 'blue' })
</script>

<template>
  <GlassCard class="metric-card" :class="`metric-card--${tone}`" role="article" :aria-label="label">
    <div class="metric-card__top">
      <span>{{ label }}</span>
      <span class="metric-card__icon" aria-hidden="true">
        <slot name="icon" />
      </span>
    </div>
    <strong>{{ value }}</strong>
    <p v-if="hint">{{ hint }}</p>
  </GlassCard>
</template>

<style scoped>
.metric-card {
  --tone: var(--lg-action);
  min-width: 0;
  min-height: 142px;
  padding: clamp(14px, 1.6vw, 22px);
  overflow-wrap: anywhere;
}

.metric-card--orange {
  --tone: #89591e;
}

.metric-card--green {
  --tone: #2e6e59;
}

.metric-card--red {
  --tone: var(--lg-danger);
}

.metric-card__top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  color: var(--lg-ink);
  font-size: 14px;
  font-weight: 600;
}

.metric-card__icon {
  display: grid;
  flex: none;
  width: 34px;
  height: 34px;
  place-items: center;
  color: var(--tone);
  background-color: var(--lg-glass-dense);
  background-image: linear-gradient(145deg, rgb(255 255 255 / 90%), color-mix(in srgb, var(--tone) 14%, transparent));
  border: 1px solid var(--lg-rim);
  border-bottom-color: var(--lg-rim-bottom);
  border-radius: var(--lg-control-radius);
  box-shadow: inset 0 1px 0 white, 0 2px 5px rgb(32 47 62 / 8%);
}

.metric-card__icon :deep(svg) {
  width: 19px;
  height: 19px;
}

strong {
  display: block;
  margin-top: 12px;
  color: var(--lg-ink);
  font-size: clamp(32px, 2.8vw, 40px);
  font-weight: 650;
  font-variant-numeric: tabular-nums;
  line-height: 1.1;
}

p {
  margin: 8px 0 0;
  color: #526171;
  font-size: 13px;
}
</style>
