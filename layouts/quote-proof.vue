<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import BrandFooter from '../components/BrandFooter.vue'

const props = defineProps({
  author: String,
  role: String,
  company: String,
  image: String
})
</script>

<template>
  <div class="slidev-layout quote-proof bg-[var(--kd-bg-soft)] w-full h-full p-16 flex flex-col relative">
    <BrandHeader theme="light" />

    <div class="mt-8 flex-1 flex flex-col items-center justify-center pt-4">
      <div class="text-[var(--kd-primary-soft)] mb-6 text-center">
        <span class="iconify text-[6rem]" data-icon="carbon:quotes"></span>
      </div>
      
      <div class="text-[2rem] font-medium text-[var(--kd-deep-space)] text-center leading-relaxed max-w-4xl mb-12">
        <slot />
      </div>
      
      <div class="flex items-center gap-5 bg-white px-8 py-4 rounded-[100px] shadow-sm border border-[var(--kd-line)]">
        <img v-if="image" :src="image" class="w-16 h-16 rounded-full object-cover">
        <div v-if="!image" class="w-16 h-16 rounded-full bg-[var(--kd-surface)] flex items-center justify-center text-[var(--kd-primary)] font-bold text-xl">
          {{ author ? author.charAt(0) : '?' }}
        </div>
        
        <div class="flex flex-col">
          <span class="font-bold text-[var(--kd-deep-space)] text-lg leading-tight">{{ author }}</span>
          <span class="text-[var(--kd-text-muted)] text-sm">
            {{ role }} <span v-if="role && company" class="px-1">&bull;</span> <span v-if="company" class="font-semibold">{{ company }}</span>
          </span>
        </div>
      </div>
    </div>

    <BrandFooter theme="light" />
  </div>
</template>
