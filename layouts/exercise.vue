<script setup>
const props = defineProps({
  title: {
    type: String,
    default: 'Übungen'
  }
})
</script>

<template>
  <div class="slidev-layout exercise w-full h-full p-12 flex flex-col relative overflow-hidden" style="background-color: var(--slide-bg);">
    
    <!-- Dotted Wave Background -->
    <div class="bg-dotted-wave"></div>

    <div class="relative z-10 w-full flex flex-col items-center h-full">
      <h1 class="text-4xl font-bold text-[var(--kd-primary)] tracking-wide mb-12">{{ title }}</h1>

      <div class="w-full flex-1 max-w-6xl w-full grid grid-cols-3 gap-6">
        <slot />
      </div>
    </div>

    <!-- Page Number -->
    <div class="absolute bottom-6 right-8 text-xs font-mono z-10" style="color: var(--slide-page-num);">
      <SlideCurrentNo />
    </div>
  </div>
</template>
