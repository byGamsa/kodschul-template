<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import ChevronBackground from '../components/ChevronBackground.vue'
import { useDarkMode } from '@slidev/client'
import { computed } from 'vue'

const { isDark } = useDarkMode()
const headerTheme = computed(() => isDark.value ? 'dark' : 'light')

const props = defineProps({
  speakerImage: String,
  title: String
})
</script>

<template>
  <div class="slidev-layout cover w-full h-full flex flex-col justify-center relative overflow-hidden" style="background-color: var(--slide-bg);">
    
    <!-- Background Elements -->
    <ChevronBackground direction="left" :intensity="0.3" class="opacity-30 dark:opacity-20" />
    <ChevronBackground direction="right" :intensity="0.3" class="opacity-30 dark:opacity-20" />

    <BrandHeader :theme="headerTheme" />

    <div class="flex-1 grid grid-cols-12 gap-4 items-center relative z-10 w-full">
      
      <!-- Speaker Image cut-out on the left -->
      <div v-if="speakerImage" class="col-span-4 col-start-2 h-full flex items-end justify-center relative">
        <div class="absolute inset-0 z-10 bottom-0 h-40 mt-auto bg-gradient-to-t from-white to-white/0 dark:from-[#0a0c10] dark:to-transparent"></div>
        <img :src="speakerImage" class="max-h-[90%] object-contain relative z-0 drop-shadow-2xl" />
      </div>
      
      <!-- Right Content Side -->
      <div :class="speakerImage ? 'col-span-6' : 'col-span-10 col-start-2'" class="flex flex-col justify-center">
        <div class="prose max-w-none" :class="isDark ? 'prose-invert' : ''">
          <slot />
        </div>
      </div>

    </div>

    <!-- Page Number -->
    <div class="absolute bottom-8 right-12 text-sm font-medium z-10" style="color: var(--slide-page-num);">
      <SlideCurrentNo />
    </div>
  </div>
</template>

<style>
.slidev-layout.cover .prose p,
.slidev-layout.cover h1 {
  font-size: 3.8rem;
  line-height: 1.1;
  font-weight: 800;
  margin: 0;
  color: var(--slide-text);
  text-shadow: 0 4px 20px rgba(0,0,0,0.1);
}

.dark .slidev-layout.cover .prose p,
.dark .slidev-layout.cover h1 {
  text-shadow: 0 4px 20px rgba(0,0,0,0.5);
}
</style>
