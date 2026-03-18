<script setup>
const props = defineProps({
  points: Array
})
</script>

<template>
  <div class="bg-[var(--kd-surface)] rounded-[16px] border-t-4 border-[var(--kd-primary)] p-6 shadow-sm">
    <h3 class="flex items-center gap-2 m-0 mb-4 text-[var(--kd-deep-space)] font-bold">
      <span class="iconify text-[var(--kd-primary)] text-2xl" data-icon="carbon:rule"></span>
      Key Takeaways
    </h3>
    <ul class="list-none p-0 m-0 flex flex-col gap-2.5">
      <li v-for="(point, index) in points" :key="index" class="flex gap-3 items-start relative pl-6">
        <div class="absolute left-0 top-2 w-2 h-2 rounded-full bg-[var(--kd-primary)]"></div>
        <div class="text-[16px] text-[var(--kd-text)] leading-snug">
          {{ point }}
        </div>
      </li>
    </ul>
  </div>
</template>
