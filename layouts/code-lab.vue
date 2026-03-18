<script setup>
import BrandHeader from '../components/BrandHeader.vue'
import BrandFooter from '../components/BrandFooter.vue'
import CodeFrame from '../components/CodeFrame.vue'

const props = defineProps({
  title: String,
  language: String
})
</script>

<template>
  <div class="slidev-layout code-lab bg-[var(--kd-deep-space)] w-full h-full p-16 flex flex-col relative">
    <BrandHeader theme="dark" />

    <div class="mt-8 flex-1 grid grid-cols-12 h-full gap-8">
      <!-- Left side: Explanation -->
      <div class="col-span-5 flex flex-col pt-4 pr-4">
        <h1 class="text-[2.2rem] font-bold text-white leading-tight mb-4">
          <slot name="title">{{ title }}</slot>
        </h1>
        <div class="w-12 h-1 bg-[var(--kd-primary)] mb-6 rounded-full"></div>
        <div class="prose prose-invert text-[1.1rem] opacity-90 leading-relaxed max-w-none">
          <slot />
        </div>
      </div>
      
      <!-- Right side: Code Window -->
      <div class="col-span-7 flex flex-col justify-center h-full">
        <CodeFrame :title="language" class="w-full max-h-[85%] overflow-hidden shadow-2xl !bg-[#000000] !border-white/20">
          <slot name="code" />
        </CodeFrame>
      </div>
    </div>

    <BrandFooter theme="dark" />
  </div>
</template>

<style>
.slidev-layout.code-lab .prose-invert strong {
  color: var(--kd-primary-soft);
}
</style>
