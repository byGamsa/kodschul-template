<script setup>
const props = defineProps({
  goals: Array
})
</script>

<template>
  <div class="bg-white rounded-[16px] border border-[var(--kd-line)] p-6 shadow-sm">
    <h3 class="flex items-center gap-2 m-0 mb-4 text-[var(--kd-deep-space)] font-bold">
      <span class="iconify text-[var(--kd-primary)] text-2xl" data-icon="carbon:bullseye"></span>
      Lernziele in diesem Modul
    </h3>
    <ul class="list-none p-0 m-0 flex flex-col gap-3">
      <li v-for="(goal, index) in goals" :key="index" class="flex gap-3 items-start bg-[var(--kd-bg-soft)] p-3 rounded-[8px]">
        <div class="text-[var(--kd-primary)] font-bold mt-0.5 text-sm">
          {{ index + 1 }}.
        </div>
        <div class="text-[15px] font-medium text-[var(--kd-text)]">
          {{ goal }}
        </div>
      </li>
    </ul>
  </div>
</template>
