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
  }
})
</script>

<template>
  <div class="slidev-layout two-column-content w-full h-full p-0 flex flex-col relative" style="background-color: var(--slide-bg);">
    <BrandHeader :theme="headerTheme" />

    <div class="flex-1 flex flex-col px-12 pb-10 pt-20">
      <div class="mb-6">
        <h1 class="text-[2.4rem] font-bold leading-tight mb-1" style="color: var(--slide-text);">{{ title }}</h1>
        <div class="w-14 h-1 bg-[var(--kd-primary)] rounded-full"></div>
      </div>

      <div class="flex-1 grid grid-cols-2 gap-6">
        <div class="flex flex-col gap-4 p-6 rounded-2xl border" style="background-color: var(--slide-card-bg); border-color: var(--slide-card-border);">
          <slot name="left" />
        </div>
        <div class="flex flex-col gap-4 p-6 rounded-2xl border" style="background-color: var(--slide-card-bg); border-color: var(--slide-card-border);">
          <slot name="right" />
        </div>
      </div>
    </div>

    <BrandFooter :theme="headerTheme" />
  </div>
</template>

<style>
.slidev-layout.two-column-content h2 {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--kd-primary);
  margin-bottom: 0.75rem;
}
.slidev-layout.two-column-content p,
.slidev-layout.two-column-content li {
  font-size: 0.95rem;
  color: var(--slide-text);
  line-height: 1.5;
}
</style>
