<script setup>
const props = defineProps({
  title: String,
  language: String
})
</script>

<template>
  <div class="rounded-[12px] bg-[var(--kd-deep-space-alt)] overflow-hidden shadow-lg border border-[var(--kd-line)]/10 my-4 shadow-xl">
    <!-- Header -->
    <div class="flex items-center px-4 py-2 bg-[var(--kd-deep-space)] border-b border-white/10">
      <div class="flex gap-1.5 mr-4">
        <div class="w-3 h-3 rounded-full bg-red-500/80"></div>
        <div class="w-3 h-3 rounded-full bg-yellow-400/80"></div>
        <div class="w-3 h-3 rounded-full bg-green-500/80"></div>
      </div>
      <div class="flex-1 text-center text-xs font-mono text-white/50 tracking-wide select-none">
        {{ title || language || 'bash' }}
      </div>
      <div class="w-[42px]"></div> <!-- Spacer to balance flex -->
    </div>
    
    <!-- Code Content -->
    <div class="p-4 text-[14px] leading-relaxed overflow-x-auto text-white">
      <slot />
    </div>
  </div>
</template>
