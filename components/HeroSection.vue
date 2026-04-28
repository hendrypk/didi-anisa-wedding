<template>
  <section id="hero" class="relative w-full h-screen overflow-hidden flex items-center justify-center">
    <!-- Parallax Background -->


    <!-- Dark overlay gradient -->
    <div class="absolute inset-0 bg-gradient-to-b from-navy-dark/70 via-navy/50 to-navy-dark/90 z-10" />

    <!-- Floating ornament particles -->
    <div class="absolute inset-0 z-10 pointer-events-none overflow-hidden">
      <div v-for="i in 8" :key="i" class="absolute w-1 h-1 rounded-full bg-gold/30" :style="{
        left: `${10 + i * 11}%`,
        top: `${20 + (i % 3) * 25}%`,
        animation: `pulse ${2 + i * 0.3}s ease-in-out ${i * 0.4}s infinite`,
      }" />
    </div>

    <!-- Content -->
<div class="relative z-20 text-center px-6 max-w-3xl mx-auto">
    <p class="font-sans text-gold/80 text-md tracking-[0.5em] uppercase mb-8 animate-fade-up text-shadow"
      style="animation-delay: 0.2s">
      {{ invitation.hero.topLabel }}
    </p>

    <div class="flex flex-col md:flex-row items-center justify-center gap-8 md:gap-16 mb-10">
      <div class="group animate-fade-up" style="animation-delay: 0.3s">
        <div class="relative w-28 h-28 md:w-32 md:h-32 mx-auto mb-4">
          <div class="absolute inset-0 rounded-full border-2 border-gold/30 group-hover:border-gold transition-colors duration-500 shadow-[0_0_15px_rgba(59,130,246,0.3)]"></div>
          <img 
            :src="invitation.hero.groomPhoto" 
            class="w-full h-full object-cover rounded-full p-1.5" 
            alt="Groom"
          />
          <a :href="`https://instagram.com/${invitation.hero.groomInstagram}`" target="_blank" class="absolute -bottom-1 -right-1 bg-navy-dark border border-gold/50 p-1.5 rounded-full text-gold hover:bg-gold hover:text-navy-dark transition-all duration-300 shadow-lg">
            <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line></svg>
          </a>
        </div>
        <h3 class="font-serif text-2xl text-cream">{{ invitation.hero.groomName }}</h3>
      </div>

      <div class="hidden md:flex items-center justify-center animate-fade-in" style="animation-delay: 0.5s">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
          <path d="M12 2 L14 10 L22 12 L14 14 L12 22 L10 14 L2 12 L10 10 Z" fill="currentColor" opacity="0.7" class="text-gold" />
        </svg>
      </div>

      <div class="group animate-fade-up" style="animation-delay: 0.4s">
        <div class="relative w-28 h-28 md:w-32 md:h-32 mx-auto mb-4">
          <div class="absolute inset-0 rounded-full border-2 border-gold/30 group-hover:border-gold transition-colors duration-500 shadow-[0_0_15px_rgba(59,130,246,0.3)]"></div>
          <img 
            :src="invitation.hero.bridePhoto" 
            class="w-full h-full object-cover rounded-full p-1.5" 
            alt="Bride"
          />
          <a :href="`https://instagram.com/${invitation.hero.brideInstagram}`" target="_blank" class="absolute -bottom-1 -right-1 bg-navy-dark border border-gold/50 p-1.5 rounded-full text-gold hover:bg-gold hover:text-navy-dark transition-all duration-300 shadow-lg">
            <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line></svg>
          </a>
        </div>
        <h3 class="font-serif text-2xl text-cream">{{ invitation.hero.brideName }}</h3>
      </div>
    </div>

    <div class="gold-divider max-w-xs mx-auto mb-6" />

    <p class="font-sans text-cream/70 text-sm md:text-base tracking-[0.3em] uppercase animate-fade-up"
      style="animation-delay: 0.6s">
      {{ invitation.hero.dateLabel }}
    </p>
    <p class="font-sans text-cream/50 text-xs tracking-[0.2em] uppercase mt-2 animate-fade-up"
      style="animation-delay: 0.8s">
      {{ invitation.hero.locationLabel }}
    </p>
  </div>

    <!-- Scroll down indicator -->
    <button 
      @click="scrollToNext"
      class="absolute bottom-8 left-1/2 -translate-x-1/2 z-20 flex flex-col items-center gap-1.5 cursor-pointer group outline-none"
    >
      <p class="font-sans text-cream/50 text-[10px] tracking-[0.3em] uppercase group-hover:text-gold transition-colors duration-300">
        {{ invitation.hero.scrollLabel }}
      </p>
      
      <div class="flex flex-col items-center -space-y-1 animate-bounce-slow group-hover:text-gold text-gold/60 transition-colors duration-300">
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5 opacity-70">
          <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5" />
        </svg>
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5 -mt-2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5" />
        </svg>
      </div>
    </button>
  </section>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'

import { useInvitationConfig } from '../composables/useInvitationConfig'

const invitation = useInvitationConfig()
const bgRef = ref<HTMLElement | null>(null)
const parallaxY = ref(0)

const scrollToNext = () => {
  // Kita targetkan ID seksi setelah Hero, biasanya 'countdown'
  const nextSection = document.getElementById('countdown')
  if (nextSection) {
    nextSection.scrollIntoView({ behavior: 'smooth' })
  }
}

function handleScroll() {
  parallaxY.value = window.scrollY * 0.4
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>
