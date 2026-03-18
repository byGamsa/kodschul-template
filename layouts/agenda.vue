<script setup>
import { computed } from 'vue'

const props = defineProps({
  title: {
    type: String,
    default: 'Inhaltsverzeichnis: Tag 1'
  }
})
</script>

<template>
  <div class="slidev-layout agenda w-full h-full p-12 flex flex-col relative overflow-hidden" style="background-color: var(--slide-bg);">
    
    <div class="bg-dotted-wave"></div>

    <div class="w-full flex justify-center mt-4 mb-8 relative z-10">
      <h1 class="text-[2.5rem] font-bold text-[var(--kd-primary)] m-0 pb-2 relative inline-block">
        {{ title }}
        <div class="absolute bottom-[-2px] left-0 w-full h-[2px] bg-gradient-to-r from-transparent via-[var(--kd-primary)] to-transparent opacity-80"></div>
      </h1>
    </div>

    <div class="flex-1 w-full max-w-5xl mx-auto flex flex-col gap-6 relative z-10" style="color: var(--slide-text);">
      <slot />
    </div>

    <div class="absolute bottom-6 right-8 text-xs font-mono z-10" style="color: var(--slide-page-num);">
      <SlideCurrentNo />
    </div>
  </div>
</template>

<style>
.slidev-layout.agenda h2,
.slidev-layout.agenda h3 {
  font-size: 1.6rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: var(--slide-text);
}
.slidev-layout.agenda li {
  color: var(--slide-text);
}
</style>
