<script setup>
const props = defineProps({
  items: Array
})
</script>

<template>
  <ul class="flex flex-col gap-3 list-none p-0 m-0">
    <li v-for="(item, index) in items" :key="index" class="flex gap-3 items-start">
      <div class="text-[var(--kd-primary)] mt-0.5">
        <span class="iconify text-xl" data-icon="carbon:checkmark-filled"></span>
      </div>
      <div class="text-[16px] text-[var(--kd-text)] leading-snug">
        {{ item }}
      </div>
    </li>
  </ul>
</template>
