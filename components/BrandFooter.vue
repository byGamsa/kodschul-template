<script setup>
const props = defineProps({
  theme: {
    type: String,
    default: 'light', // 'light' or 'dark'
  },
  showPageNumber: {
    type: Boolean,
    default: true
  }
})
</script>

<template>
  <footer class="absolute bottom-0 left-0 w-full p-8 flex justify-between items-end z-10 text-xs font-medium tracking-wide" :class="theme === 'dark' ? 'text-[rgba(255,255,255,0.5)]' : 'text-[var(--kd-text-muted)]'">
    <div>
      <slot name="left" />
    </div>
    <div v-if="showPageNumber" class="slidev-page-number">
      <SlideCurrentNo />
    </div>
  </footer>
</template>

<style scoped>
.slidev-page-number {
  /* Let slidev handle default numbering or override here */
}
</style>
