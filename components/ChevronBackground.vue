<script setup>
import { useDarkMode } from '@slidev/client'
import { computed } from 'vue'

const { isDark } = useDarkMode()

const props = defineProps({
  direction: {
    type: String,
    default: 'right' // 'right' points > , 'left' points <
  },
  intensity: {
    type: Number,
    default: 1 // 1 for full opacity, 0.5 for half
  },
  bg: {
    type: String,
    default: 'var(--slide-bg)'
  }
})

// Compute dynamic styles based on theme
const baseChevronColor = computed(() => isDark.value ? 'var(--kd-deep-space-alt)' : 'var(--kd-primary-soft)')
const baseChevronOpacity = computed(() => isDark.value ? 0.4 : 0.3)
const glowFilter = computed(() => isDark.value ? 'drop-shadow(0 0 8px var(--kd-primary))' : 'none')
const mainStrokeOpacity = computed(() => isDark.value ? 1 : 0.8)

// Opacities for the layered lines - made more visible in light mode
const getLayerOpacity = (isDark, baseOpacity) => {
  return isDark ? baseOpacity : Math.min(1, baseOpacity * 1.5)
}
</script>

<template>
  <div class="absolute top-0 bottom-0 pointer-events-none h-full overflow-hidden flex items-center justify-center transition-opacity duration-500" 
       :class="[
         direction === 'right' ? 'right-0 w-[400px] justify-end' : 'left-0 w-[400px] justify-start',
       ]"
       :style="{ opacity: intensity }">
    
    <svg viewBox="0 0 200 800" class="h-[120%] w-full" :class="direction === 'left' ? 'rotate-180' : ''" preserveAspectRatio="none">
      <!-- Deep base chevron -->
      <path d="M -50 -100 L 150 400 L -50 900" fill="none" :stroke="baseChevronColor" stroke-width="20" :opacity="baseChevronOpacity" />
      
      <!-- Layered lines -->
      <path d="M -20 0 L 150 400 L -20 800" fill="none" class="stroke-[var(--kd-primary-strong)]" stroke-width="2.5" :style="{ filter: glowFilter, opacity: mainStrokeOpacity }" />
      
      <path d="M -40 0 L 130 400 L -40 800" fill="none" class="stroke-[var(--kd-primary)]" stroke-width="2" :opacity="getLayerOpacity(isDark, 0.8)" />
      <path d="M -60 0 L 110 400 L -60 800" fill="none" class="stroke-[var(--kd-primary)]" stroke-width="1.5" :opacity="getLayerOpacity(isDark, 0.5)" />
      <path d="M -80 0 L 90 400 L -80 800" fill="none" class="stroke-[var(--kd-primary)]" stroke-width="1.2" :opacity="getLayerOpacity(isDark, 0.3)" />
      <path d="M -100 0 L 70 400 L -100 800" fill="none" class="stroke-[var(--kd-primary)]" stroke-width="1" :opacity="getLayerOpacity(isDark, 0.2)" />
      <path d="M -120 0 L 50 400 L -120 800" fill="none" class="stroke-[var(--kd-primary)]" stroke-width="0.8" :opacity="getLayerOpacity(isDark, 0.1)" />
      <path d="M -140 0 L 30 400 L -140 800" fill="none" class="stroke-[var(--kd-primary)]" stroke-width="0.5" :opacity="getLayerOpacity(isDark, 0.05)" />
    </svg>

    <!-- Overlay gradient - uses the bg prop to match the slide background -->
    <div class="absolute inset-0 bg-gradient-to-l from-transparent via-transparent"
         :style="{ '--tw-gradient-to': bg }"
         :class="direction === 'left' ? 'rotate-180' : ''"></div>

  </div>
</template>
