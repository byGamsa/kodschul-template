<script setup>
const props = defineProps({
  name: String,
  role: String,
  image: {
    type: String,
    default: 'https://via.placeholder.com/150'
  }
})
</script>

<template>
  <div class="flex items-center gap-6 bg-white p-6 rounded-[20px] shadow-sm border border-[var(--kd-line)]">
    <img :src="image" :alt="name" class="w-24 h-24 rounded-full object-cover shadow-sm border-2 border-[var(--kd-surface)]" />
    <div>
      <h3 class="text-[22px] font-bold text-[var(--kd-deep-space)] mb-1 m-0">{{ name }}</h3>
      <div class="text-[var(--kd-primary)] font-semibold text-[15px] mb-3">{{ role }}</div>
      <div class="text-[var(--kd-text-muted)] text-[14px] leading-snug">
        <slot />
      </div>
    </div>
  </div>
</template>
