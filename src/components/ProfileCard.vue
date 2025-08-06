<template>
  <div 
    class="relative group max-w-sm w-full mx-auto transform transition-all duration-700 ease-out"
    :class="[
      isVisible ? 'translate-y-0 opacity-100' : 'translate-y-8 opacity-0',
      className
    ]"
    @mouseenter="isHovered = true"
    @mouseleave="isHovered = false"
  >
    <!-- Background com efeito glassmorphism -->
    <div class="relative">
      <AnimatedWaves />
      <HolographicBorder :is-active="isHovered" />
      <FloatingParticles :is-hovered="isHovered" />
      
      <div 
        class="relative z-10 p-8 backdrop-blur-xl bg-white/10 border border-white/20 rounded-3xl shadow-2xl transform transition-all duration-500"
        :class="{ 'scale-105 shadow-3xl bg-white/20': isHovered }"
      >
        <!-- Header futurístico -->
        <div class="relative mb-6">
          <!-- Avatar com efeito holográfico -->
          <div class="relative mx-auto w-24 h-24 mb-4">
            <div 
              class="absolute inset-0 rounded-full bg-gradient-to-r from-blue-400 via-purple-500 to-pink-500 opacity-0 blur-md transition-opacity duration-500"
              :class="{ 'opacity-60 animate-pulse': isHovered }"
            />
            
            <img 
              :src="getProfileImage()"
              :alt="name"
              class="relative z-10 w-full h-full rounded-full object-cover border-2 border-white/30 shadow-2xl transition-all duration-500"
              :class="{ 'border-white/60 scale-110': isHovered }"
              @error="handleImageError"
            />
            
            <!-- Status online -->
            <div 
              class="absolute bottom-1 right-1 w-4 h-4 rounded-full bg-gradient-to-r from-green-400 to-blue-500 border-2 border-white shadow-lg transition-all duration-300"
              :class="{ 'animate-ping': isHovered }"
            />
          </div>

          <!-- Nome com efeito neon -->
          <h3 
            class="font-bold text-center mb-2 text-xl bg-gradient-to-r from-white via-blue-100 to-purple-100 bg-clip-text text-transparent transition-all duration-500"
            :class="{ 'scale-105 drop-shadow-lg': isHovered }"
          >
            {{ name }}
          </h3>
          
          <!-- Cargo -->
          <p class="text-center text-white/80 text-sm mb-1 font-medium">
            {{ role }}
          </p>
          
          <!-- Especialidade -->
          <div 
            class="mx-auto w-fit px-3 py-1 rounded-full text-xs bg-gradient-to-r from-blue-500/20 to-purple-500/20 border border-white/20 text-white/90 transition-all duration-300"
            :class="{ 'border-white/40 bg-gradient-to-r from-blue-500/30 to-purple-500/30': isHovered }"
          >
            {{ specialty }}
          </div>
        </div>

        <!-- Empresa com efeito hover -->
        <div 
          class="flex items-center justify-center gap-3 mb-6 p-3 rounded-xl bg-white/10 border border-white/20 transition-all duration-300"
          :class="{ 'bg-white/20 border-white/30': isHovered }"
        >
          <img 
            :src="companyLogo"
            :alt="company"
            class="w-8 h-8 rounded-lg object-contain bg-white/90 p-1"
            @error="handleCompanyLogoError"
          />
          <span class="text-white/90 text-sm font-semibold">
            {{ company }}
          </span>
        </div>

        <!-- Avaliação interativa -->
        <div class="flex items-center justify-between mb-6">
          <div class="flex items-center gap-2">
            <div class="flex gap-1">
              <Star3D
                v-for="i in 5"
                :key="i"
                :filled="i <= Math.floor(rating)"
                :delay="(i - 1) * 100"
              />
            </div>
            <span class="text-white/80 text-sm font-bold">
              {{ rating }}
            </span>
          </div>
          
          <div class="text-right">
            <div class="text-white/90 text-sm font-bold">
              {{ totalRatings }}k
            </div>
            <div class="text-white/60 text-xs">
              reviews
            </div>
          </div>
        </div>

        <!-- Footer com botão futurístico -->
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2">
            <img 
              src="https://www.griinstitute.org/assets/img/country_flags/1x1/br.svg"
              :alt="country"
              class="w-5 h-5 rounded"
            />
            <span class="text-white/80 text-sm">
              {{ country }}
            </span>
          </div>
          
          <FuturisticChatButton 
            :user-name="name"
            @click="handleChatClick"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, defineEmits } from 'vue'
import AnimatedWaves from './AnimatedWaves.vue'
import HolographicBorder from './HolographicBorder.vue'
import FloatingParticles from './FloatingParticles.vue'
import Star3D from './Star3D.vue'
import FuturisticChatButton from './FuturisticChatButton.vue'

// Import das imagens
import Profile1 from "../assets/image/profile-1.png"
import Profile2 from "../assets/image/profile-2.png"
import Profile3 from "../assets/image/profile-3.png"
import Profile4 from "../assets/image/profile-4.png"
import Profile5 from "../assets/image/profile-5.png"
import Profile6 from "../assets/image/profile-6.png"

const props = defineProps({
  name: {
    type: String,
    default: "Armless John"
  },
  role: {
    type: String,
    default: "Software Developer"
  },
  company: {
    type: String,
    default: "GRI Institute"
  },
  country: {
    type: String,
    default: "Brasil"
  },
  rating: {
    type: Number,
    default: 5.0
  },
  totalRatings: {
    type: Number,
    default: 2.4
  },
  profileImageNumber: {
    type: Number,
    default: 1
  },
  companyLogo: {
    type: String,
    default: "https://cdn.griinstitute.org/uploads/crm_company/0033600000DmrRO_Marketing_Edited_Logo_2025-06-14_01-23-10.jpg"
  },
  className: {
    type: String,
    default: ""
  },
  specialty: {
    type: String,
    default: "AI & Machine Learning"
  }
})

const emit = defineEmits(['chatClick'])

const isHovered = ref(false)
const isVisible = ref(false)

// Array com todas as imagens de perfil
const profileImages = {
  1: Profile1,
  2: Profile2,
  3: Profile3,
  4: Profile4,
  5: Profile5,
  6: Profile6
}

const getProfileImage = () => {
  return profileImages[props.profileImageNumber] || Profile3
}

const handleImageError = (e) => {
  e.target.src = "https://via.placeholder.com/96x96/667eea/ffffff?text=👤"
}

const handleCompanyLogoError = (e) => {
  e.target.src = "https://via.placeholder.com/32x32/667eea/ffffff?text=🏢"
}

const handleChatClick = () => {
  emit('chatClick', props.name)
}

onMounted(() => {
  setTimeout(() => {
    isVisible.value = true
  }, 100)
})
</script>