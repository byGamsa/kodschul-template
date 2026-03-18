<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import ChevronBackground from '../components/ChevronBackground.vue'
import { useDarkMode } from '@slidev/client'
import { computed } from 'vue'

const { isDark } = useDarkMode()
const headerTheme = computed(() => isDark.value ? 'dark' : 'light')

const props = defineProps({
  message: {
    type: String,
    default: 'Vielen Dank für Ihre Teilnahme!'
  },
  subMessage: {
    type: String,
    default: 'Ihr Referent & das Team von Kodschul.com'
  }
})
</script>

<template>
  <div class="slidev-layout closing w-full h-full p-16 flex flex-col relative overflow-hidden" style="background-color: var(--slide-bg);">
    
    <BrandHeader :theme="headerTheme" title="Veranstalter" />
    
    <div class="absolute -bottom-20 -right-20 pointer-events-none z-0 transform scale-75 origin-bottom-right">
      <ChevronBackground direction="right" :intensity="0.8" />
    </div>

    <div class="relative z-10 w-full flex-1 grid grid-cols-12 gap-8 items-center mt-16 h-full pb-8">
      
      <div class="col-span-7 flex flex-col justify-center h-full">
        <h1 class="text-[3.2rem] font-bold text-[var(--kd-primary)] leading-[1.15] mb-5">
          {{ message }}
        </h1>
        <p class="text-[1.1rem] opacity-90 max-w-md leading-relaxed" style="color: var(--slide-text);">
          {{ subMessage }}
        </p>
      </div>

      <div class="col-span-5 flex flex-col items-end text-right pb-8 space-y-1 text-[0.95rem]" style="color: var(--slide-text-soft);">
        <slot />
      </div>

    </div>

    <div class="absolute bottom-6 left-8 text-xs font-mono z-10" style="color: var(--slide-page-num);">
      <SlideCurrentNo />
    </div>
  </div>
</template>
