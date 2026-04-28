<template>
  <section id="countdown" class="relative py-20 md:py-28 overflow-hidden">
    <div class="max-w-4xl mx-auto px-6">
      
      <div 
        class="relative overflow-hidden bg-white border border-gold/20 rounded-3xl p-10 md:p-20 shadow-2xl backdrop-blur-md reveal"
        style="box-shadow: 0 0 50px -12px rgba(197, 163, 88, 0.1);"
      >
        <div class="absolute top-0 left-0 w-32 h-32 opacity-20 pointer-events-none">
          <div class="absolute top-8 left-8 w-px h-16 bg-gold" />
          <div class="absolute top-8 left-8 w-16 h-px bg-gold" />
        </div>
        <div class="absolute bottom-0 right-0 w-32 h-32 opacity-20 pointer-events-none rotate-180">
          <div class="absolute top-8 left-8 w-px h-16 bg-gold" />
          <div class="absolute top-8 left-8 w-16 h-px bg-gold" />
        </div>

        <div class="relative z-10 text-center">
          <p class="font-sans text-gold/70 text-[10px] md:text-xs tracking-[0.5em] uppercase mb-4">
            {{ invitation.countdown.sectionLabel }}
          </p>

          <h2 class="font-serif text-3xl md:text-5xl text-cream mb-10 leading-tight">
            {{ invitation.countdown.title }}
          </h2>

          <div class="grid grid-cols-4 gap-3 md:gap-6 max-w-2xl mx-auto">
            <div v-for="unit in countdownUnits" :key="unit.label" class="flex flex-col items-center">
              
              <div class="w-full bg-gold/10 border border-gold/10 rounded-xl py-4 md:py-8 backdrop-blur-sm">
                <span class="block font-serif text-2xl md:text-5xl text-gold font-light tracking-tighter">
                  {{ String(unit.value).padStart(2, '0') }}
                </span>
                <p class="font-sans text-[8px] md:text-[10px] text-cream/40 uppercase tracking-[0.2em] mt-2">
                  {{ unit.label }}
                </p>
              </div>

            </div>
          </div>

          <div class="mt-12 pt-8">
            <p class="font-sans text-cream/40 text-xs md:text-sm tracking-[0.2em]">
              {{ invitation.countdown.weddingDateLabel }}
            </p>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>
<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'

import { useInvitationConfig } from '../composables/useInvitationConfig'

const invitation = useInvitationConfig()
const targetDate = new Date(invitation.countdown.targetDate)

const days = ref(0)
const hours = ref(0)
const minutes = ref(0)
const seconds = ref(0)

const countdownUnits = computed(() => [
  { value: days.value, label: invitation.countdown.units.days },
  { value: hours.value, label: invitation.countdown.units.hours },
  { value: minutes.value, label: invitation.countdown.units.minutes },
  { value: seconds.value, label: invitation.countdown.units.seconds },
])

function updateCountdown() {
  const now = new Date()
  const diff = targetDate.getTime() - now.getTime()

  if (diff <= 0) {
    days.value = hours.value = minutes.value = seconds.value = 0
    return
  }

  days.value = Math.floor(diff / (1000 * 60 * 60 * 24))
  hours.value = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60))
  minutes.value = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60))
  seconds.value = Math.floor((diff % (1000 * 60)) / 1000)
}

let timer: ReturnType<typeof setInterval>

onMounted(() => {
  updateCountdown()
  timer = setInterval(updateCountdown, 1000)

  // Scroll reveal
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) e.target.classList.add('visible')
      })
    },
    { threshold: 0.2 }
  )
  document.querySelectorAll('#countdown .reveal').forEach((el) => observer.observe(el))
})

onUnmounted(() => clearInterval(timer))
</script>
