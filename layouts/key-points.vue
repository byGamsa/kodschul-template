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
  columns: {
    type: Number,
    default: 3
  }
})
</script>

<template>
  <div class="slidev-layout key-points w-full h-full p-0 flex flex-col relative" style="background-color: var(--slide-bg);">
    <BrandHeader :theme="headerTheme" />

    <div class="flex-1 flex flex-col items-start px-12 pb-10 pt-20">
      <div class="w-full mb-8">
        <h1 class="text-[2.4rem] font-bold leading-tight mb-1" style="color: var(--slide-text);">{{ title }}</h1>
        <div class="w-14 h-1 bg-[var(--kd-primary)] rounded-full"></div>
      </div>

      <div 
        class="flex-1 w-full grid gap-5"
        :style="`grid-template-columns: repeat(${columns}, 1fr);`"
      >
        <slot />
      </div>
    </div>

    <BrandFooter :theme="headerTheme" />
  </div>
</template>

<style>
.slidev-layout.key-points .key-card h3 {
  font-size: 1rem;
  font-weight: 700;
  color: var(--slide-text);
  margin: 0;
}
.slidev-layout.key-points .key-card p,
.slidev-layout.key-points .key-card li {
  font-size: 0.85rem;
  color: var(--slide-text-muted);
  margin: 0;
  line-height: 1.5;
}
</style>
