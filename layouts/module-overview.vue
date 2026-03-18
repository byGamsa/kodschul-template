<script setup>
import StepFlow from '../components/StepFlow.vue'

const props = defineProps({
  title: {
    type: String,
    default: 'Modul Aufbau'
  },
  steps: {
    type: Array,
    default: () => []
  }
})
</script>

<template>
  <div class="slidev-layout module-overview w-full h-full p-16 flex flex-col items-center justify-center relative overflow-hidden" style="background-color: var(--slide-bg);">
    
    <!-- Dotted Wave Background -->
    <div class="bg-dotted-wave"></div>

    <div class="relative z-10 w-full flex flex-col items-center gap-16">
      
      <h1 class="text-4xl font-bold tracking-widest" style="color: var(--slide-text);">{{ title }}</h1>

      <!-- Flow Diagram -->
      <div v-if="steps && steps.length" class="w-full flex justify-center">
        <StepFlow :steps="steps" />
      </div>
      <div v-else class="w-full">
        <slot />
      </div>

    </div>

    <!-- Page Number -->
    <div class="absolute bottom-6 right-8 text-xs font-mono z-10" style="color: var(--slide-page-num);">
      <SlideCurrentNo />
    </div>
  </div>
</template>
