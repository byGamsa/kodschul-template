<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import { useDarkMode } from '@slidev/client'
import { computed } from 'vue'

const { isDark } = useDarkMode()
const headerTheme = computed(() => isDark.value ? 'dark' : 'light')
</script>

<template>
  <div class="slidev-layout participants w-full h-full p-16 flex flex-col relative overflow-hidden" style="background-color: var(--slide-bg);">
    <BrandHeader :theme="headerTheme" title="Wer seid ihr?" />

    <div class="mt-8 flex-1 flex flex-col items-center justify-center relative z-10 w-full h-full">
      <div class="text-[1.2rem] max-w-2xl w-full mx-auto" style="color: var(--slide-text);">
        <slot />
      </div>
    </div>
  </div>
</template>

<style>
.slidev-layout.participants ul.list-chevron li {
  color: var(--slide-text) !important;
}
</style>
