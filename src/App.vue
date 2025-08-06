<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-900 via-purple-900 to-slate-900 relative overflow-hidden">
    <!-- Background pattern -->
    <div class="absolute inset-0 opacity-10">
      <div class="absolute inset-0 bg-[radial-gradient(circle_at_50%_50%,rgba(120,119,198,0.3),rgba(255,255,255,0))]" />
      <div class="absolute inset-0 bg-[conic-gradient(from_90deg_at_50%_50%,#000,#fff,#000)] opacity-5" />
    </div>

    <div class="relative z-10 py-12 px-4">
      <div class="max-w-7xl mx-auto">
        <!-- Header futurístico -->
        <div class="text-center mb-16">
          <h1 class="text-6xl font-bold mb-4 bg-gradient-to-r from-blue-400 via-purple-400 to-pink-400 bg-clip-text text-transparent">
            Future Profiles
          </h1>
          <p class="text-white/70 text-xl">
            Next-Generation Professional Cards With Holographic UI/UX
          </p>
        </div>
        
        <!-- Grid responsivo -->
        <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-12 mb-16">
          <ProfileCard
            v-for="(profile, index) in profiles"
            :key="index"
            :name="profile.name"
            :role="profile.role"
            :company="profile.company"
            :rating="profile.rating"
            :total-ratings="profile.totalRatings"
            :specialty="profile.specialty"
            :profile-image-number="profile.profileImageNumber"
            @chat-click="handleChatClick"
          />
        </div>

        <!-- Status message -->
        <Transition name="fade">
          <div v-if="selectedProfile" class="fixed bottom-8 right-8 z-50 p-4 rounded-2xl bg-gradient-to-r from-blue-500 to-purple-600 text-white shadow-2xl animate-bounce">
            🚀 Conectando com {{ selectedProfile }}...
          </div>
        </Transition>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ProfileCard from './components/ProfileCard.vue'

const selectedProfile = ref(null)

const profiles = ref([
  {
    name: "Armless John",
    role: "Software Developer",
    company: "GRI Institute",
    rating: 5.0,
    totalRatings: 2.4,
    specialty: "AI & Machine Learning",
    profileImageNumber: 1
  },
  {
    name: "Ana Silva Santos",
    role: "AI Research Director",
    company: "NeuroTech Labs",
    rating: 4.9,
    totalRatings: 3.2,
    specialty: "Neural Networks",
    profileImageNumber: 2
  },
  {
    name: "Marcus Chen",
    role: "Quantum Computing Lead",
    company: "Quantum Dynamics",
    rating: 3.5,
    totalRatings: 2.8,
    specialty: "Quantum Algorithms",
    profileImageNumber: 3
  },
  {
    name: "Sofia Rodriguez",
    role: "Blockchain Architect",
    company: "CryptoFuture Inc",
    rating: 4.9,
    totalRatings: 4.1,
    specialty: "DeFi Protocols",
    profileImageNumber: 5
  }, 
  {
    name: "Isabella Thompson",
    role: "VR Experience Designer",
    company: "MetaVerse Studios",
    rating: 4.7,
    totalRatings: 2.9,
    specialty: "Immersive Design",
    profileImageNumber: 4
  },
  {
    name: "Pamela Jackson",
    role: "Web3 Innovator",
    company: "Google",
    rating: 4.7,
    totalRatings: 2.9,
    specialty: "Backend Development",
    profileImageNumber: 6
  }
])

const handleChatClick = (name) => {
  selectedProfile.value = name
  
  // Remove message after 3 seconds
  setTimeout(() => {
    selectedProfile.value = null
  }, 3000)
}
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>