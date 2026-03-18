<script setup>
const props = defineProps({
  events: {
    type: Array,
    required: true,
    // { time: '9:00 - 10:30', duration: '(1,5 Stunden)', items: ['Lab 1.1', 'Lab 1.2'], position: 'top' | 'bottom', title: 'Kurze Pause' }
  }
})
</script>

<template>
  <div class="w-full flex items-center justify-between relative mt-20 px-8">
    <!-- The horizontal line -->
    <div class="absolute left-8 right-8 h-1 top-1/2 -translate-y-1/2 z-0 rounded-full" style="background-color: var(--slide-border);"></div>

    <!-- The event nodes -->
    <div v-for="(event, i) in events" :key="i" class="relative z-10 flex flex-col items-center min-w-[120px]">
      
      <!-- Top Bubble -->
      <div v-if="event.position === 'top'" class="absolute bottom-6 flex flex-col items-center animate-fade-in whitespace-nowrap">
        <div v-if="event.time" class="bg-[var(--kd-primary-soft)] text-center py-2 px-5 rounded-2xl mb-3 shadow-lg border border-[var(--kd-primary)] relative">
          <div class="font-bold text-[var(--kd-primary-strong)]">{{ event.time }}</div>
          <div class="text-[var(--kd-primary)] font-medium text-sm">{{ event.duration }}</div>
          <!-- Triangle pointer down -->
          <div class="absolute -bottom-2 left-1/2 -translate-x-1/2 w-0 h-0 border-l-[8px] border-r-[8px] border-t-[8px] border-transparent border-t-[var(--kd-primary)]"></div>
          <div class="absolute -bottom-[7px] left-1/2 -translate-x-1/2 w-0 h-0 border-l-[7px] border-r-[7px] border-t-[7px] border-transparent border-t-[var(--kd-primary-soft)]"></div>
        </div>
        <div v-else-if="event.title" class="text-sm font-semibold opacity-70 mb-3">{{ event.title }}</div>
      </div>

      <!-- Center Node -->
      <div class="w-4 h-4 rounded-full bg-[var(--kd-primary)] ring-2 ring-[var(--kd-primary-soft)]/30 z-10" style="border: 4px solid var(--slide-bg);"></div>

      <!-- Bottom Bubble -->
      <div v-if="event.position === 'bottom'" class="absolute top-6 flex flex-col items-center animate-fade-in whitespace-nowrap">
        <div v-if="event.time" class="bg-[var(--kd-primary-soft)] text-center py-2 px-5 rounded-2xl mt-3 shadow-lg border border-[var(--kd-primary)] relative">
          <!-- Triangle pointer up -->
          <div class="absolute -top-2 left-1/2 -translate-x-1/2 w-0 h-0 border-l-[8px] border-r-[8px] border-b-[8px] border-transparent border-b-[var(--kd-primary)]"></div>
          <div class="absolute -top-[7px] left-1/2 -translate-x-1/2 w-0 h-0 border-l-[7px] border-r-[7px] border-b-[7px] border-transparent border-b-[var(--kd-primary-soft)]"></div>
          
          <div class="font-bold text-[var(--kd-primary-strong)]">{{ event.time }}</div>
          <div class="text-[var(--kd-primary)] font-medium text-sm">{{ event.duration }}</div>
        </div>
        <div v-else-if="event.title" class="text-sm font-semibold opacity-70 mt-3">{{ event.title }}</div>
        
        <!-- List below bottom bubble or top bubble if specified -->
      </div>
      
      <!-- Bulletpoints container -->
      <div v-if="event.items && event.items.length" class="absolute top-full mt-24 text-sm whitespace-nowrap text-left"
           :class="event.position === 'top' ? 'mt-6' : 'mt-24'"
           style="color: var(--slide-text-muted);">
        <ul class="list-none p-0 m-0">
          <li v-for="(item, idx) in event.items" :key="idx" class="flex gap-2 mb-1 items-center">
            <span class="w-1.5 h-1.5 rounded-full bg-[var(--kd-primary)] opacity-60"></span>
            {{ item }}
          </li>
        </ul>
      </div>

    </div>
  </div>
</template>
