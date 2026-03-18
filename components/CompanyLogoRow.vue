<script setup>
const props = defineProps({
  logos: {
    type: Array, // Array of image URLs
    required: true
  }
})
</script>

<template>
  <div class="flex flex-wrap items-center justify-center gap-10 opacity-70">
    <div v-for="(logo, index) in logos" :key="index" class="h-12 flex items-center justify-center grayscale transition-all duration-300 hover:grayscale-0 hover:opacity-100">
      <img :src="logo" class="max-h-full max-w-[140px] object-contain" />
    </div>
  </div>
</template>
