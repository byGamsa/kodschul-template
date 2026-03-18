<script setup>
const props = defineProps({
  type: {
    type: String,
    default: 'info' // 'info', 'warning', 'danger', 'success'
  },
  title: String
})
</script>

<template>
  <div 
    class="border-l-4 p-4 rounded-r-[12px] my-4 shadow-sm"
    :class="{
      'bg-[var(--kd-primary-soft)] border-[var(--kd-primary)]': type === 'info',
      'bg-amber-50 border-[var(--kd-warning)]': type === 'warning',
      'bg-red-50 border-[var(--kd-danger)]': type === 'danger',
      'bg-green-50 border-[var(--kd-success)]': type === 'success',
    }"
  >
    <div v-if="title" class="font-bold mb-1 flex items-center gap-2" :class="{
      'text-[var(--kd-primary-strong)]': type === 'info',
      'text-[var(--kd-warning)]': type === 'warning',
      'text-[var(--kd-danger)]': type === 'danger',
      'text-[var(--kd-success)]': type === 'success',
    }">
      <span v-if="type === 'info'" class="iconify" data-icon="carbon:information"></span>
      <span v-if="type === 'warning'" class="iconify" data-icon="carbon:warning"></span>
      <span v-if="type === 'danger'" class="iconify" data-icon="carbon:warning-alt"></span>
      <span v-if="type === 'success'" class="iconify" data-icon="carbon:checkmark-outline"></span>
      {{ title }}
    </div>
    <div class="text-[15px] leading-snug" :class="{
      'text-[var(--kd-primary-strong)]': type === 'info',
      'text-amber-900': type === 'warning',
      'text-red-900': type === 'danger',
      'text-green-900': type === 'success',
    }">
      <slot />
    </div>
  </div>
</template>
