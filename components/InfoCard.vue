<script setup>
const props = defineProps({
  title: String,
  icon: String, // Iconify icon string optionally
  variant: {
    type: String,
    default: 'default', // 'default', 'primary', 'muted'
  }
})
</script>

<template>
  <div 
    class="rounded-[16px] p-6 border transition-all duration-300"
    :class="{
      'bg-white border-[var(--kd-line)] shadow-sm hover:shadow-md': variant === 'default',
      'bg-[var(--kd-surface)] border-[var(--kd-primary-soft)]': variant === 'primary',
      'bg-[var(--kd-bg-soft)] border-[var(--kd-line)]': variant === 'muted'
    }"
  >
    <div v-if="title || icon" class="flex items-center gap-3 mb-3">
      <div v-if="icon" class="text-[var(--kd-primary)] text-xl">
        <span class="iconify" :data-icon="icon"></span>
      </div>
      <h3 v-if="title" class="m-0 text-lg font-semibold">{{ title }}</h3>
    </div>
    <div class="text-[var(--kd-text)] text-[15px] leading-relaxed">
      <slot />
    </div>
  </div>
</template>
