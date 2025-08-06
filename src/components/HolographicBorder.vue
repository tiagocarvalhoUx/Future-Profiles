<template>
  <div 
    class="absolute inset-0 rounded-3xl bg-gradient-to-r from-blue-500 via-purple-500 via-pink-500 to-red-500 opacity-0 blur-sm transition-all duration-500"
    :class="{ 'opacity-50 animate-pulse': isActive }"
  />
</template>

<script setup>
defineProps({
  isActive: {
    type: Boolean,
    default: false
  }
})
</script>