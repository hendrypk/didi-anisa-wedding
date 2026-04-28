<template>
  <div :style="themeStyles">
    <Transition name="opening">
      <OpeningAnimation 
        v-if="!opened" 
        @opened="handleOpened" 
        @start-music="handleStartMusic" 
      />
    </Transition>

    <template v-if="opened">
      <MusicPlayer :auto-play-key="musicAutoPlayKey" :visible="true" />
      <FloatingNav :sections="invitation.navigation.sections" />
      
      <!-- <div class="fixed left-4 bottom-6 z-40 bg-navy-dark/85 border border-gold/30 p-3 backdrop-blur-sm transition-all">
        <div v-if="themeMinimized">
          <button @click="themeMinimized = false" class="p-2 text-gold/70 hover:text-gold">⚙️</button>
        </div>
        <div v-else class="flex flex-col gap-2">
          <div class="flex justify-between items-center">
            <span class="text-[10px] text-cream/60 tracking-widest uppercase">Theme</span>
            <button @click="themeMinimized = true" class="text-gold/70 text-lg">−</button>
          </div>
          <div class="flex items-center gap-2">
            <select v-model="selectedPreset" @change="persistTheme" class="luxury-input text-xs px-2 py-1">
              <option v-for="(p, id) in invitation.theme.presets" :key="id" :value="id">
                {{ p.label }}
              </option>
            </select>
            <button @click="toggleTone" class="border border-gold/30 text-gold text-[10px] px-2 py-1 uppercase">
              {{ selectedTone === 'dark' ? 'Dark' : 'Light' }}
            </button>
          </div>
        </div>
      </div> -->

      <NuxtPage />
    </template>
  </div>
</template>

<script setup lang="ts">
import { useInvitationConfig } from './composables/useInvitationConfig'

import { useHead } from 'nuxt/app'
import { computed, onMounted, ref, watch } from 'vue'


const invitation = useInvitationConfig()
const opened = ref(false)
const musicAutoPlayKey = ref(0)
const themeMinimized = ref(true)

// Theme Logic
const selectedPreset = ref(invitation.theme.defaultPreset)
const selectedTone = ref('light') // Standar undangan biasanya Light di awal

const handleOpened = () => opened.value = true
const handleStartMusic = () => musicAutoPlayKey.value++
const toggleTone = () => {
  selectedTone.value = selectedTone.value === 'dark' ? 'light' : 'dark'
  persistTheme()
}

const persistTheme = () => {
  if (process.client) {
    localStorage.setItem('themePreset', selectedPreset.value)
    localStorage.setItem('themeTone', selectedTone.value)
  }
}

// Helpers for CSS Variables
const hexToRgb = (hex: string) => {
  const r = parseInt(hex.slice(1, 3), 16), g = parseInt(hex.slice(3, 5), 16), b = parseInt(hex.slice(5, 7), 16)
  return `${r} ${g} ${b}`
}

const themeStyles = computed(() => {
  const colors = invitation.theme.presets[selectedPreset.value]?.[selectedTone.value] || invitation.theme.presets.classic.light
  return {
    '--color-navy': hexToRgb(colors.navy),
    '--color-navy-dark': hexToRgb(colors.navyDark),
    '--color-gold': hexToRgb(colors.gold),
    '--color-gold-light': hexToRgb(colors.goldLight),
    '--color-gold-dark': hexToRgb(colors.goldDark),
    '--color-cream': hexToRgb(colors.cream),
    '--font-serif': invitation.theme.fonts.serif,
    '--font-sans': invitation.theme.fonts.sans,
  }
})

useHead({
  title: invitation.meta.title,
  meta: [{ name: 'description', content: invitation.meta.description }]
})

onMounted(() => {
  if (process.client) {
    const p = localStorage.getItem('themePreset'); if (p) selectedPreset.value = p
    const t = localStorage.getItem('themeTone'); if (t) selectedTone.value = t
  }
})
</script>

<style>
:root {
  --bg-dark: rgb(var(--color-navy-dark));
  --text-gold: rgb(var(--color-gold));
  --text-cream: rgb(var(--color-cream));
}
.opening-leave-active { transition: opacity 0.8s ease; }
.opening-leave-to { opacity: 0; }
</style>