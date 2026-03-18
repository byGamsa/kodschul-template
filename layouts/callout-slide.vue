<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import BrandFooter from '../components/BrandFooter.vue'

const props = defineProps({
  type: {
    type: String,
    default: 'primary' // 'primary', 'dark', 'warning'
  },
  icon: {
    type: String,
    default: 'carbon:idea'
  }
})
</script>

<template>
  <div 
    class="slidev-layout callout-slide w-full h-full p-16 flex flex-col relative"
    :class="{
      'bg-[var(--kd-primary)] text-white': type === 'primary',
      'bg-[var(--kd-deep-space)] text-white': type === 'dark',
      'bg-amber-400 text-amber-950': type === 'warning'
    }"
  >
    <!-- Use dark header if bg is light warning, else light header (white logo) -->
    <BrandHeader :theme="type === 'warning' ? 'light' : 'dark'" />

    <div class="mt-4 flex-1 flex flex-col items-center justify-center text-center max-w-4xl mx-auto w-full">
      <div 
        class="w-24 h-24 rounded-full flex items-center justify-center mb-10 shadow-lg"
        :class="{
          'bg-white text-[var(--kd-primary)]': type === 'primary',
          'bg-[var(--kd-primary)] text-white': type === 'dark',
          'bg-amber-950 text-amber-400': type === 'warning'
        }"
      >
        <span class="iconify text-[3.5rem]" :data-icon="icon"></span>
      </div>
      
      <div 
        class="prose text-[2.2rem] leading-tight font-bold max-w-none text-balance"
        :class="{
          'prose-invert': type === 'primary' || type === 'dark'
        }"
      >
        <slot />
      </div>
    </div>

    <BrandFooter :theme="type === 'warning' ? 'light' : 'dark'" />
  </div>
</template>
