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
    default: 'Vergleich'
  },
  leftLabel: {
    type: String,
    default: 'Option A'
  },
  rightLabel: {
    type: String,
    default: 'Option B'
  },
  leftColor: {
    type: String,
    default: 'primary'
  },
  rightColor: {
    type: String,
    default: 'danger'
  }
})

const colorMap = {
  primary: '#4FC3D8',
  success: '#16A34A',
  danger: '#DC2626',
  warning: '#D97706'
}
</script>

<template>
  <div class="slidev-layout comparison w-full h-full p-0 flex flex-col relative" style="background-color: var(--slide-bg);">
    <BrandHeader :theme="headerTheme" />

    <div class="flex-1 flex flex-col px-12 pb-10 pt-20">
      <div class="mb-6">
        <h1 class="text-[2.2rem] font-bold leading-tight mb-1" style="color: var(--slide-text);">{{ title }}</h1>
        <div class="w-14 h-1 bg-[var(--kd-primary)] rounded-full"></div>
      </div>

      <div class="flex-1 grid grid-cols-2 gap-6">
        <!-- Left Column -->
        <div class="flex flex-col rounded-2xl overflow-hidden border" style="border-color: var(--slide-card-border);">
          <div class="py-3 px-5 text-white font-bold text-lg text-center" :style="{ backgroundColor: colorMap[leftColor] || colorMap.primary }">
            {{ leftLabel }}
          </div>
          <div class="flex-1 p-6" style="background-color: var(--slide-card-bg);">
            <slot name="left" />
          </div>
        </div>

        <!-- Right Column -->
        <div class="flex flex-col rounded-2xl overflow-hidden border" style="border-color: var(--slide-card-border);">
          <div class="py-3 px-5 text-white font-bold text-lg text-center" :style="{ backgroundColor: colorMap[rightColor] || colorMap.danger }">
            {{ rightLabel }}
          </div>
          <div class="flex-1 p-6" style="background-color: var(--slide-card-bg);">
            <slot name="right" />
          </div>
        </div>
      </div>
    </div>

    <BrandFooter :theme="headerTheme" />
  </div>
</template>

<style>
.slidev-layout.comparison li {
  padding: 0.4rem 0;
  border-bottom: 1px solid var(--slide-border);
  color: var(--slide-text);
  font-size: 0.95rem;
}
.slidev-layout.comparison li:last-child {
  border-bottom: none;
}
</style>
