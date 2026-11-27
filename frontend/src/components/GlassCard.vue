<script setup lang="ts">
import '@/styles/liquid.css'

interface GlassCardProps {
  material?: 'clear' | 'frosted'
}

withDefaults(defineProps<GlassCardProps>(), { material: 'clear' })
</script>

<template>
  <div class="glass-card rounded-card" :data-material="material">
    <slot />
  </div>
</template>

<style scoped>
.glass-card {
  --card-fill: var(--lg-glass);
  --card-blur: var(--lg-blur);
  --card-highlight: rgb(255 255 255 / 68%);
  border: 1px solid var(--lg-rim);
  border-bottom-color: var(--lg-rim-bottom);
  background-color: var(--card-fill);
  background-image: linear-gradient(155deg, var(--card-highlight), transparent 45%, rgb(145 164 185 / 8%));
  box-shadow: var(--lg-rest);
  -webkit-backdrop-filter: blur(var(--card-blur)) saturate(150%);
  backdrop-filter: blur(var(--card-blur)) saturate(150%);
  transition: box-shadow 180ms ease;
}

.glass-card[data-material="frosted"] {
  --card-fill: var(--lg-glass-dense);
}

@media (hover: hover) and (pointer: fine) {
  .glass-card:hover {
    --card-highlight: rgb(255 255 255 / 82%);
    --card-blur: 22px;
    box-shadow: var(--lg-hover);
  }
}

@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .glass-card { background-color: #eff3f6; }
}
</style>
