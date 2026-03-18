<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import { useDarkMode } from '@slidev/client'
import { computed } from 'vue'

const { isDark } = useDarkMode()
const headerTheme = computed(() => isDark.value ? 'dark' : 'light')

// Dynamically load all images from assets/images/partner
const partnerImages = Object.values(import.meta.glob('../assets/images/partner/*.{png,jpg,jpeg,svg,webp}', { eager: true, import: 'default' }))

const props = defineProps({
  title: {
    type: String,
    default: 'Trusted by great Companies'
  }
})
</script>

<template>
  <div class="slidev-layout clients w-full h-full p-12 flex flex-col relative overflow-hidden" style="background-color: var(--slide-bg);">
    
    <BrandHeader :theme="headerTheme" :title="title" />
    
    <div class="bg-dotted-wave"></div>

    <div class="relative z-10 w-full flex-1 flex flex-col items-center justify-center mt-6 mx-auto max-w-6xl">
      
      <div v-if="partnerImages.length > 0" class="w-full grid grid-cols-5 lg:grid-cols-8 gap-x-8 gap-y-6 justify-items-center items-center mb-6">
        <div v-for="(img, idx) in partnerImages" :key="idx" class="w-full h-16 sm:h-20 flex justify-center items-center p-1 transition-transform hover:scale-110 duration-300">
          <img :src="img" 
               class="max-w-full max-h-full object-contain transition-all duration-300 drop-shadow-sm"
               :class="isDark ? 'grayscale opacity-60 hover:grayscale-0 hover:opacity-100' : 'invert grayscale opacity-70 hover:opacity-100'" />
        </div>
      </div>

      <div class="text-center w-full" style="color: var(--slide-text);">
        <slot />
      </div>
    </div>

    <div class="absolute bottom-6 right-8 text-xs font-mono z-10" style="color: var(--slide-page-num);">
      <SlideCurrentNo />
    </div>
  </div>
</template>
