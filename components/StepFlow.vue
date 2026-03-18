<script setup>
const props = defineProps({
  steps: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <div class="flex items-center justify-center gap-4 w-full h-full relative z-10">
    <template v-for="(step, index) in steps" :key="index">
      
      <!-- Chevron Box -->
      <div class="relative w-48 h-16 bg-[var(--kd-primary-strong)] flex items-center justify-center text-white font-bold text-lg shadow-lg"
           style="clip-path: polygon(0% 0%, 100% 0%, 100% 75%, 50% 100%, 0% 75%);">
        {{ step }}
      </div>

      <!-- Arrow joining boxes (except for the last one) -->
      <div v-if="index < steps.length - 1" class="text-white opacity-80 font-bold mx-2">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <line x1="5" y1="12" x2="19" y2="12"></line>
          <polyline points="12 5 19 12 12 19"></polyline>
        </svg>
      </div>

    </template>
  </div>
</template>

<style scoped>
/* Adjust chevron pointing shape */
.clip-chevron {
  /* This creates a box that points down slightly at the center bottom, like the screenshot */
  clip-path: polygon(0% 0%, 100% 0%, 100% 80%, 50% 100%, 0% 80%);
}
</style>
