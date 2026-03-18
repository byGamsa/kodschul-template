<script setup>
const props = defineProps({
  value: String,
  label: String
})
</script>

<template>
  <div class="bg-white rounded-[16px] p-6 border border-[var(--kd-line)] shadow-sm flex flex-col items-center justify-center text-center">
    <div class="text-[40px] font-bold text-[var(--kd-primary)] leading-none mb-2 font-alt">
      {{ value }}
    </div>
    <div class="text-[14px] font-medium text-[var(--kd-text-muted)] uppercase tracking-wider">
      {{ label }}
    </div>
  </div>
</template>

<style scoped>
.font-alt {
  font-family: var(--kd-font-alt);
}
</style>
