<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import BrandFooter from '../components/BrandFooter.vue'
</script>

<template>
  <div class="slidev-layout content-focus bg-bg w-full h-full p-16 flex flex-col relative">
    <BrandHeader theme="light" />

    <div class="mt-4 flex-1 flex flex-col items-center justify-center pt-8">
      <h1 class="text-[2.5rem] font-bold text-[var(--kd-deep-space)] text-center max-w-4xl mb-6">
        <slot name="title" />
      </h1>
      <div class="w-16 h-1 bg-[var(--kd-primary)] mb-10 rounded-full mx-auto"></div>
      
      <div class="w-full max-w-4xl prose text-[var(--kd-text)] text-[1.1rem] leading-relaxed">
        <slot />
      </div>
    </div>

    <BrandFooter theme="light" />
  </div>
</template>
