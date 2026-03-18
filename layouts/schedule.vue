<script setup>
import HorizontalTimeline from '../components/HorizontalTimeline.vue'
</script>

<template>
  <div class="slidev-layout schedule w-full h-full flex flex-col relative overflow-hidden justify-center items-center" style="background-color: var(--slide-bg); padding: 0;">
    
    <!-- The horizontal timeline handles its full rendering -->
    <div class="w-full max-w-6xl mx-auto">
      <slot />
    </div>

    <!-- Page Number -->
    <div class="absolute bottom-6 right-8 text-xs font-mono z-10" style="color: var(--slide-page-num);">
      <SlideCurrentNo />
    </div>
  </div>
</template>

<style>
.slidev-layout.schedule {
  padding: 0;
}
</style>
