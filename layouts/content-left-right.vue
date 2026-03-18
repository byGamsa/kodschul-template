<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import BrandFooter from '../components/BrandFooter.vue'
</script>

<template>
  <div class="slidev-layout content-left-right bg-bg w-full h-full p-16 flex flex-col relative">
    <BrandHeader theme="light" />

    <div class="mt-8 flex-1 grid grid-cols-12 h-full">
      <div class="col-span-5 flex flex-col pr-8 h-full pt-4">
        <h1 class="text-[2.2rem] font-bold text-[var(--kd-deep-space)] leading-tight mb-4">
          <slot name="title" />
        </h1>
        <div class="w-12 h-1 bg-[var(--kd-primary)] mb-6 rounded-full"></div>
        <div class="prose text-[var(--kd-text)] text-[1.05rem] leading-relaxed">
          <slot name="left" />
        </div>
      </div>
      
      <div class="col-span-7 flex flex-col justify-center bg-[var(--kd-bg-soft)] rounded-[20px] p-8 border border-[var(--kd-line)] relative overflow-hidden h-[90%] my-auto">
        <div class="relative z-10 h-full w-full flex flex-col justify-center">
          <slot name="right" />
        </div>
      </div>
    </div>

    <BrandFooter theme="light" />
  </div>
</template>
