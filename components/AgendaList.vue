<script setup>
const props = defineProps({
  items: {
    type: Array,
    required: true,
    // [{ label: 'Intro', active: true, time: '09:00' }]
  }
})
</script>

<template>
  <div class="flex flex-col gap-4 w-full">
    <div 
      v-for="(item, index) in items" 
      :key="index"
      class="flex items-center gap-4 p-4 rounded-[12px] transition-all"
      :class="{
        'bg-[var(--kd-primary)] text-white shadow-md scale-[1.02]': item.active,
        'bg-[var(--kd-bg-soft)] text-[var(--kd-text)] border border-[var(--kd-line)]': !item.active
      }"
    >
      <div 
        class="w-10 h-10 rounded-full flex items-center justify-center font-bold font-alt text-[15px] shrink-0"
        :class="item.active ? 'bg-white text-[var(--kd-primary)]' : 'bg-white text-[var(--kd-text-muted)] shadow-sm'"
      >
        {{ index + 1 }}
      </div>
      <div class="flex-1 font-semibold text-[18px]">
        {{ item.label }}
      </div>
      <div v-if="item.time" class="text-[14px] font-mono tracking-wider opacity-80" :class="item.active ? 'text-white' : 'text-[var(--kd-text-muted)]'">
        {{ item.time }}
      </div>
    </div>
  </div>
</template>
