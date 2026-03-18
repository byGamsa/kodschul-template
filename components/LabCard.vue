<script setup>
import SectionBadge from './SectionBadge.vue'

const props = defineProps({
  labNumber: String,
  title: String,
  time: String
})
</script>

<template>
  <div class="bg-[var(--kd-surface)] rounded-[18px] border-l-4 border-[var(--kd-primary)] p-6 shadow-sm">
    <div class="flex items-start justify-between mb-4">
      <SectionBadge :text="`Lab ${labNumber}`" type="primary" />
      <div v-if="time" class="flex items-center gap-1.5 text-[var(--kd-text-muted)] text-sm font-medium">
        <span class="iconify blur-none" data-icon="carbon:time"></span>
        {{ time }}
      </div>
    </div>
    
    <h3 class="text-xl font-bold mb-2 text-[var(--kd-deep-space)]">{{ title }}</h3>
    
    <div class="text-[var(--kd-text)] text-[15px] leading-relaxed">
      <slot />
    </div>
  </div>
</template>
