<template>
  <button
    @click="handleClick"
    :disabled="isCharging"
    class="relative group p-3 rounded-2xl bg-gradient-to-r from-blue-600 via-purple-600 to-indigo-600 hover:from-blue-500 hover:via-purple-500 hover:to-indigo-500 transform transition-all duration-300 hover:scale-110 shadow-lg hover:shadow-2xl"
    :class="{ 'animate-pulse': isCharging }"
  >
    <!-- Efeito de energia -->
    <div class="absolute inset-0 rounded-2xl bg-gradient-to-r from-blue-400 to-purple-400 opacity-0 group-hover:opacity-30 blur-sm transition-opacity duration-300" />
    
    <!-- Ícone -->
    <div 
      class="relative z-10 transition-transform duration-300"
      :class="[
        isCharging ? 'rotate-180' : 'group-hover:rotate-12'
      ]"
    >
      <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z" />
      </svg>
    </div>
    
    <!-- Loading effect -->
    <div v-if="isCharging" class="absolute inset-0 rounded-2xl overflow-hidden">
      <div class="absolute inset-0 bg-gradient-to-r from-transparent via-white to-transparent opacity-30 transform -skew-x-12 animate-pulse" />
    </div>
  </button>
</template>

<script setup>
import { ref, defineEmits } from 'vue'

defineProps({
  userName: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['click'])

const isCharging = ref(false)

const handleClick = () => {
  isCharging.value = true
  setTimeout(() => {
    isCharging.value = false
    emit('click')
  }, 1000)
}
</script>