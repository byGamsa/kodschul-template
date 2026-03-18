<script setup>
const props = defineProps({
  text: String,
  type: {
    type: String,
    default: 'primary' // 'primary', 'dark', 'light'
  }
})
</script>

<template>
  <div 
    class="inline-block px-3 py-1 rounded-[6px] text-xs font-bold tracking-wider uppercase"
    :class="{
      'bg-[var(--kd-primary)] text-white': type === 'primary',
      'bg-[var(--kd-deep-space)] text-white': type === 'dark',
      'bg-[var(--kd-primary-soft)] text-[var(--kd-primary-strong)]': type === 'light'
    }"
  >
    {{ text }}
  </div>
</template>
