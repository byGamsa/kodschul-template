<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import { useDarkMode } from '@slidev/client'
import { computed } from 'vue'

const { isDark } = useDarkMode()
const headerTheme = computed(() => isDark.value ? 'dark' : 'light')

const props = defineProps({
  name: String,
  role: String,
  company: String,
  image: String
})
</script>

<template>
  <div class="slidev-layout speaker w-full h-full p-10 flex flex-col relative overflow-hidden" style="background-color: var(--slide-bg);">
    <BrandHeader :theme="headerTheme" title="Veranstalter" />

    <div class="mt-4 flex-1 w-full relative z-10 flex flex-col overflow-hidden">
      
      <!-- Top content: Image & List -->
      <div class="flex-1 flex flex-row items-stretch min-h-0 pt-4">
        
        <!-- Left Column: Image -->
        <div class="flex-1 flex items-center justify-center">
          <div class="relative w-44 h-44 rounded-full border-2 border-dashed p-2 shadow-2xl shrink-0" style="border-color: var(--slide-border); background-color: var(--slide-overlay);">
            <div class="absolute inset-0 bg-[var(--kd-primary)] opacity-10 blur-xl rounded-full"></div>
            <img v-if="image" :src="image" class="w-full h-full rounded-full object-cover grayscale brightness-90 contrast-125 relative z-10" />
            <div v-else class="w-full h-full rounded-full flex flex-col items-center justify-center relative z-10" style="color: var(--slide-text-muted); background-color: var(--slide-overlay);">
              <span class="iconify text-[4.5rem] mb-2" data-icon="carbon:user"></span>
              <span class="text-[0.65rem] tracking-widest leading-none">Trainerfoto</span>
            </div>
          </div>
        </div>

        <!-- Right Column: Referent & List -->
        <div class="flex-1 flex flex-col items-end pr-8 overflow-hidden min-h-0" style="color: var(--slide-text);">
          
          <div class="w-full max-w-sm flex flex-col h-full overflow-hidden">
            <!-- Referent title & divider -->
            <div class="w-full text-right shrink-0">
              <div class="text-4xl font-bold text-[var(--kd-primary)] font-alt mb-2">
                Referent
              </div>
              <div class="w-full h-px bg-gradient-to-l from-[var(--kd-primary)] to-transparent opacity-40"></div>
            </div>

            <!-- List slot -->
            <div class="w-full mt-4 pl-4 shrink-0 list-container overflow-y-visible">
              <slot />
            </div>
          </div>

        </div>
      </div>
      
      <!-- Bottom Footer: Name, Role, Company -->
      <div class="w-full shrink-0 pl-16 pb-2 pt-2">
        <h2 class="text-3xl font-bold mb-1 leading-none font-sans" style="color: var(--slide-text);">{{ name }}</h2>
        <div class="text-[var(--kd-primary-strong)] opacity-90 text-[1rem] leading-snug">
          {{ role }} <br/>
          {{ company }}
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>
.list-container :deep(ul.list-chevron) {
  font-size: 0.85rem !important;
  margin-top: 0 !important;
  margin-bottom: 0 !important;
  display: flex !important;
  flex-direction: column !important;
  gap: 0.35rem !important;
}

.list-container :deep(ul.list-chevron li) {
  color: var(--slide-text) !important;
  margin-bottom: 0 !important;
  line-height: 1.25 !important;
}

.list-container :deep(ul.list-chevron li::before) {
  color: var(--kd-primary) !important;
}
</style>
