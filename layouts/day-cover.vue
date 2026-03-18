<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import SectionBadge from '../components/SectionBadge.vue'
import { useDarkMode } from '@slidev/client'
import { computed } from 'vue'

const { isDark } = useDarkMode()
const headerTheme = computed(() => isDark.value ? 'dark' : 'light')

const props = defineProps({
  day: String,
  date: String
})
</script>

<template>
  <div class="slidev-layout day-cover w-full h-full flex flex-col items-center justify-center text-center relative" style="background-color: var(--slide-bg);">
    <BrandHeader :theme="headerTheme" />

    <div class="z-10 flex flex-col items-center max-w-[800px]">
      <SectionBadge v-if="day" :text="day" type="primary" class="mb-6 scale-125" />
      
      <div class="max-w-none mb-6" style="color: var(--slide-text);">
        <slot />
      </div>

      <div v-if="date" class="font-mono text-[var(--kd-primary)] tracking-widest uppercase opacity-80 mt-4">
        {{ date }}
      </div>
    </div>

    <div class="absolute inset-0 bg-gradient-to-b from-transparent to-[var(--kd-primary)]/5 pointer-events-none"></div>
  </div>
</template>

<style>
.slidev-layout.day-cover h1 {
  font-size: 4rem;
  line-height: 1.1;
  font-weight: 800;
  margin: 0;
  font-family: var(--kd-font-alt);
  color: var(--slide-text);
}
.slidev-layout.day-cover p {
  font-size: 1.25rem;
  opacity: 0.7;
  margin-top: 1rem;
  color: var(--slide-text);
}
</style>
