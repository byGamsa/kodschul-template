<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import BrandFooter from '../components/BrandFooter.vue'
import SectionBadge from '../components/SectionBadge.vue'

const props = defineProps({
  labId: String,
  title: String,
  time: String
})
</script>

<template>
  <div class="slidev-layout lab-intro bg-[var(--kd-surface)] w-full h-full p-16 flex flex-col relative border-t-[8px] border-[var(--kd-primary)]">
    <BrandHeader theme="light" />

    <div class="mt-4 flex-1 flex flex-col justify-center items-center text-center max-w-4xl mx-auto w-full">
      <SectionBadge v-if="labId" :text="`Lab ${labId}`" type="primary" class="mb-6 scale-110" />
      
      <h1 class="text-[3rem] font-bold text-[var(--kd-deep-space)] mb-6 leading-tight">{{ title }}</h1>
      
      <div v-if="time" class="bg-white px-5 py-2 rounded-full border border-[var(--kd-primary-soft)] text-[var(--kd-primary)] font-semibold flex items-center gap-2 mb-10 shadow-sm">
        <span class="iconify" data-icon="carbon:time"></span>
        {{ time }}
      </div>
      
      <div class="w-full text-left bg-white p-8 rounded-[20px] shadow-sm border border-[var(--kd-line)]">
        <h3 class="flex items-center gap-2 text-[var(--kd-primary-strong)] m-0 mb-4 font-bold text-lg">
          <span class="iconify" data-icon="carbon:flag"></span>
          Zielsetzung
        </h3>
        <div class="prose text-[var(--kd-text)] leading-relaxed max-w-none">
          <slot />
        </div>
      </div>
    </div>

    <BrandFooter theme="light" />
  </div>
</template>
