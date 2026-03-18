<script setup>
import { computed } from 'vue'

const props = defineProps({
  theme: {
    type: String,
    default: 'light', // 'light' or 'dark'
  },
  title: {
    type: String,
    default: '' // Additional | title text (e.g. "Über uns")
  }
})

// Brand wordmark should be Brand Violet on light backgrounds, White on dark backgrounds
const logoSrc = computed(() => props.theme === 'dark' 
  ? '/assets/images/kodschul-logo-light.png' 
  : '/assets/images/kodschul-logo-dark.png'
)
const textColor = computed(() => props.theme === 'dark' ? 'text-white' : 'text-[var(--kd-deep-space)]')
</script>

<template>
  <header class="absolute top-0 left-0 w-full p-8 px-10 to-transparent flex justify-between items-start z-[100]">
    <div class="flex items-center gap-4">
      <!-- logo image -->
      <img :src="logoSrc" class="h-8 w-auto object-contain" alt="kodschul logo" />
      
      <!-- Optional Pipe & Title -->
      <div v-if="title" class="flex items-center gap-4">
        <span class="w-[2px] h-6 block" :class="props.theme === 'dark' ? 'bg-white/30' : 'bg-[var(--kd-primary)]/30'"></span>
        <span class="font-bold text-xl tracking-tight leading-none font-sans" :class="textColor">{{ title }}</span>
      </div>
    </div>
    
    <slot name="right" />
  </header>
</template>
