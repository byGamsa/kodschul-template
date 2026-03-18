<script setup>
const props = defineProps({
  steps: {
    type: Array,
    required: true,
    // [{ title: String, description: String }]
  }
})
</script>

<template>
  <div class="relative pl-6 py-2">
    <!-- Vertical Line -->
    <div class="absolute left-6 top-6 bottom-6 w-0.5 bg-[var(--kd-line)] -translate-x-1/2 rounded"></div>
    
    <div v-for="(step, index) in steps" :key="index" class="relative mb-8 last:mb-0">
      <!-- Node -->
      <div class="absolute left-0 top-1 w-5 h-5 bg-white border-4 border-[var(--kd-primary)] rounded-full -translate-x-1/2 z-10"></div>
      
      <!-- Content -->
      <div class="pl-8">
        <h4 class="text-[18px] font-bold text-[var(--kd-deep-space)] m-0 mb-1 leading-tight">{{ step.title }}</h4>
        <div class="text-[15px] text-[var(--kd-text-muted)] leading-relaxed">
          {{ step.description }}
        </div>
      </div>
    </div>
  </div>
</template>
