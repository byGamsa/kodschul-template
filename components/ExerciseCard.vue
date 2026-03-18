<script setup>
const props = defineProps({
  title: {
    type: String,
    default: 'Übung'
  },
  time: String
})
</script>

<template>
  <div class="bg-[var(--kd-primary-soft)] rounded-[16px] p-6 border border-[var(--kd-primary-strong)]/20 rel">
    <div class="flex items-center gap-3 mb-3">
      <div class="bg-[var(--kd-primary)] text-white w-8 h-8 rounded-full flex items-center justify-center shadow-sm">
        <span class="iconify text-lg" data-icon="carbon:task"></span>
      </div>
      <h3 class="m-0 text-xl font-bold text-[var(--kd-primary-strong)] flex-1">{{ title }}</h3>
      <div v-if="time" class="text-[var(--kd-primary-strong)] text-sm font-medium flex items-center gap-1.5 bg-white/50 px-3 py-1 rounded-full">
        <span class="iconify" data-icon="carbon:time"></span>
        {{ time }}
      </div>
    </div>
    
    <div class="text-[var(--kd-text)] text-[15px] leading-relaxed mt-2 pl-11">
      <slot />
    </div>
  </div>
</template>
