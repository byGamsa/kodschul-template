<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import ChevronBackground from '../components/ChevronBackground.vue'
import { useDarkMode } from '@slidev/client'
import { computed } from 'vue'

const { isDark } = useDarkMode()
const headerTheme = computed(() => isDark.value ? 'dark' : 'light')

const props = defineProps({
  title: {
    type: String,
    default: 'Results & Impact!'
  },
  mainStatValue: String,
  mainStatLabel: String,
})
</script>

<template>
  <div class="slidev-layout about w-full h-full p-14 flex flex-col relative overflow-hidden" style="background-color: var(--slide-bg);">
    
    <!-- Background element right -->
    <ChevronBackground direction="right" :intensity="0.3" class="opacity-10" />

    <BrandHeader :theme="headerTheme" title="Über uns" />

    <div class="flex-1 flex flex-col w-full pt-20 pb-4">
      <!-- Top Section: Header & Text -->
      <div class="flex flex-row items-center w-full mb-4 relative z-10 max-w-[90%] mx-auto">
      <!-- Left: Title -->
      <div class="flex-1 pr-4">
        <h1 class="text-[2.2rem] font-extrabold font-sans" style="color: var(--slide-text);">
          {{ title }}
        </h1>
      </div>
      <!-- Right: Main text -->
      <div class="flex-1 pl-4 text-[1.1rem] leading-snug" style="color: var(--slide-text);">
        <slot />
      </div>
    </div>

    <!-- Divider -->
    <div class="w-full h-px opacity-20 my-6 relative z-10 max-w-[90%] mx-auto" style="background-color: var(--slide-text);"></div>

    <!-- Bottom Section: Stats -->
    <div class="flex flex-row flex-1 w-full max-w-[90%] mx-auto mt-6 relative z-10">
      
      <!-- Left: Main Stat -->
      <div class="flex-[0.8] pr-12 flex flex-col justify-start">
        <div class="text-[6.5rem] font-bold leading-none mb-6 tracking-tight" style="color: var(--kd-primary);">
          {{ mainStatValue }}
        </div>
        <div class="text-[0.95rem] leading-snug font-medium" style="color: var(--slide-text);">
          {{ mainStatLabel }}
        </div>
      </div>

      <!-- Right: 2x2 Stats Grid -->
      <div class="flex-[1.2] pl-8">
        <div class="grid grid-cols-2 gap-x-12 gap-y-12 stats-grid w-full">
          <slot name="stats" />
        </div>
      </div>

    </div>

    </div>

    <!-- Page Number -->
    <div class="absolute bottom-6 right-8 text-xs font-mono z-10 opacity-50" style="color: var(--slide-page-num);">
      <SlideCurrentNo />
    </div>
  </div>
</template>

<style>
/* Stats Layout Helpers specific for this layout */
.slidev-layout.about .stats-grid .stat-block {
  display: flex;
  flex-direction: column;
}
.slidev-layout.about .stats-grid .stat-value {
  font-size: 3rem;
  font-weight: 800;
  line-height: 1.1;
  color: var(--kd-primary);
  margin-bottom: 0.5rem;
  letter-spacing: -0.02em;
}
.slidev-layout.about .stats-grid .stat-label {
  font-size: 0.95rem;
  line-height: 1.4;
  color: var(--slide-text);
}
.slidev-layout.about .stats-grid .stat-label strong {
  color: var(--slide-text);
  font-weight: 700;
}
</style>
