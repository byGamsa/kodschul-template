<script setup>
import { useDarkMode } from '@slidev/client'
import { computed } from 'vue'
import ChevronBackground from '../components/ChevronBackground.vue'

const { isDark } = useDarkMode()

const props = defineProps({
  title: String
})

const bgColor = computed(() => isDark.value ? 'var(--slide-bg-alt)' : 'var(--slide-bg)')
</script>

<template>
  <div class="slidev-layout section-divider w-full h-full flex flex-col justify-center relative overflow-hidden" :style="{ backgroundColor: bgColor }">
    
    <!-- Huge side chevrons -->
    <ChevronBackground direction="left" :intensity="0.3" :bg="bgColor" class="opacity-20" />
    <ChevronBackground direction="right" :intensity="0.3" :bg="bgColor" class="opacity-20" />

    <div class="flex flex-col items-center justify-center h-full gap-4 relative z-10 mt-[-2rem]">
      
      <!-- Logo icon -->
      <img src="/assets/images/kodschul-icon.png" alt="Kodschul" class="h-28 object-contain mb-8 drop-shadow-2xl relative z-10" />

      <!-- Title / Content -->
      <div class="text-center max-w-3xl">
        <h1 v-if="title || $frontmatter.title" style="color: var(--slide-text);">{{ title || $frontmatter.title }}</h1>
        <slot />
      </div>

    </div>

    <!-- Page Number -->
    <div class="absolute bottom-6 right-8 text-xs font-mono z-10" style="color: var(--slide-page-num);">
      <SlideCurrentNo />
    </div>

  </div>
</template>

<style scoped>
.slidev-layout.section-divider h1 {
  font-size: 2.5rem;
  line-height: 1.2;
  font-weight: 800;
  margin: 0;
  letter-spacing: -0.01em;
  color: var(--slide-text);
}

.slidev-layout.section-divider :deep(p) {
  font-size: 1.25rem;
  margin-top: 1rem;
  opacity: 0.8;
}
</style>
