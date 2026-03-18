<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import BrandFooter from '../components/BrandFooter.vue'
import { useDarkMode } from '@slidev/client'
import { computed } from 'vue'

const { isDark } = useDarkMode()
const headerTheme = computed(() => isDark.value ? 'dark' : 'light')

const props = defineProps({
  title: {
    type: String,
    default: ''
  },
  image: {
    type: String,
    default: ''
  },
  imageAlign: {
    type: String,
    default: 'right'
  }
})
</script>

<template>
  <div class="slidev-layout image-right w-full h-full p-0 flex flex-col relative" style="background-color: var(--slide-bg);">
    <BrandHeader :theme="headerTheme" />

    <div class="flex-1 grid grid-cols-12 px-12 pb-10 pt-20 gap-8 items-center">
      
      <!-- Text Column -->
      <div 
        class="flex flex-col justify-center"
        :class="imageAlign === 'right' ? 'col-span-6 col-start-1' : 'col-span-6 col-start-7 row-start-1'"
      >
        <h1 class="text-[2.2rem] font-bold leading-tight mb-3" style="color: var(--slide-text);">{{ title }}</h1>
        <div class="w-12 h-1 bg-[var(--kd-primary)] rounded-full mb-5"></div>
        <div class="text-[1.05rem] leading-relaxed" style="color: var(--slide-text);">
          <slot />
        </div>
      </div>

      <!-- Image Column -->
      <div 
        class="flex items-center justify-center rounded-2xl overflow-hidden h-full"
        :class="imageAlign === 'right' ? 'col-span-6 col-start-7' : 'col-span-6 col-start-1 row-start-1'"
        style="background-color: var(--slide-overlay);"
      >
        <img v-if="image" :src="image" class="w-full h-full object-cover rounded-2xl" :alt="title" />
        <div v-else class="flex flex-col items-center justify-center w-full h-full min-h-[300px] rounded-2xl" style="color: var(--slide-text-muted); background-color: var(--slide-overlay);">
          <span class="iconify text-[6rem]" data-icon="carbon:image"></span>
          <span class="text-sm mt-2 tracking-wide">Bild hier einfügen</span>
        </div>
      </div>

    </div>

    <BrandFooter :theme="headerTheme" />
  </div>
</template>
