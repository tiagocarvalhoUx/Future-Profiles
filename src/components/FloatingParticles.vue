<template>
  <div class="absolute inset-0 pointer-events-none overflow-hidden">
    <div
      v-for="i in 8"
      :key="i"
      class="absolute w-1 h-1 bg-gradient-to-r from-blue-400 to-purple-500 rounded-full transition-all duration-1000 ease-out"
      :class="{ 'opacity-100 animate-bounce': isHovered, 'opacity-0': !isHovered }"
      :style="{
        left: `${Math.random() * 100}%`,
        top: `${Math.random() * 100}%`,
        animationDelay: `${i * 200}ms`,
        animationDuration: `${1000 + i * 300}ms`
      }"
    />
  </div>
</template>

<script setup>
defineProps({
  isHovered: {
    type: Boolean,
    default: false
  }
})
</script>