<template>
  <div 
    class="relative transform transition-all duration-300 hover:scale-125 cursor-pointer"
    @mouseenter="isAnimating = true"
    @animationend="isAnimating = false"
  >
    <svg 
      viewBox="0 0 24 24" 
      class="w-5 h-5 transition-all duration-500"
      :class="[
        filled ? 'text-yellow-400' : 'text-gray-300',
        { 'animate-spin': isAnimating }
      ]"
      :style="{ animationDelay: `${delay}ms` }"
    >
      <path
        fill="currentColor"
        d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"
      />
    </svg>
    
    <!-- Efeito de brilho -->
    <div 
      class="absolute inset-0 rounded-full bg-gradient-to-r from-yellow-200 to-yellow-400 opacity-0 blur-md transition-opacity duration-300"
      :class="{ 'opacity-60': filled && isAnimating }"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineProps({
  filled: {
    type: Boolean,
    default: false
  },
  delay: {
    type: Number,
    default: 0
  }
})

const isAnimating = ref(false)
</script>