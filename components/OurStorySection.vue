<template>
  <section id="story" class="relative py-15 md:py-20 overflow-hidden">
    <div class="absolute inset-0 z-10" />

    <div class="max-w-4xl mx-auto px-6">
      <div 
        class="relative overflow-hidden bg-white border border-gold/20 rounded-3xl p-8 md:p-20 shadow-2xl backdrop-blur-md reveal"
        style="box-shadow: 0 0 50px -12px rgba(0, 0, 0, 0.5);"
      >
        <div class="absolute top-0 left-0 w-24 h-24 opacity-30 pointer-events-none">
          <div class="absolute top-6 left-6 w-px h-12 bg-gold" />
          <div class="absolute top-6 left-6 w-12 h-px bg-gold" />
        </div>
        <div class="absolute bottom-0 right-0 w-24 h-24 opacity-30 pointer-events-none rotate-180">
          <div class="absolute top-6 left-6 w-px h-12 bg-gold" />
          <div class="absolute top-6 left-6 w-12 h-px bg-gold" />
        </div>

        <div class="relative z-10">
          <div class="text-center mb-20">
            <p class="font-sans text-gold/70 text-[10px] md:text-xs tracking-[0.5em] uppercase mb-4">
              {{ invitation.story.sectionLabel }}
            </p>
            <h2 class="font-serif text-3xl md:text-5xl text-gold mb-6 tracking-wide">
              {{ invitation.story.title }}
            </h2>
            <div class="flex items-center justify-center gap-3">
              <div class="h-px w-12 bg-gradient-to-r from-transparent to-gold/40" />
              <div class="w-1.5 h-1.5 rotate-45 border border-gold/60" />
              <div class="h-px w-12 bg-gradient-to-l from-transparent to-gold/40" />
            </div>
          </div>

          <div class="relative">
            <div class="absolute left-4 md:left-1/2 md:-translate-x-1/2 top-0 bottom-0 w-px bg-gradient-to-b from-transparent via-gold/20 to-transparent" />

            <div 
              v-for="(entry, index) in storyEntries" 
              :key="entry.year" 
              class="relative flex items-start md:items-center mb-16 last:mb-0 group"
              :class="index % 2 === 0 ? 'md:flex-row-reverse' : ''"
            >
              <div class="absolute left-4 md:left-1/2 md:-translate-x-1/2 flex items-center justify-center">
                <div class="w-3 h-3 rounded-full bg-gold shadow-[0_0_15px_rgba(197,163,88,0.6)] z-10 border border-navy" />
                <div class="absolute w-8 h-8 bg-gold/10 rounded-full animate-pulse" />
              </div>

              <div class="w-full md:w-1/2 pl-12 md:pl-0" :class="index % 2 === 0 ? 'md:pr-16 text-left md:text-right' : 'md:pl-16 text-left'">
                <div class="reveal" :class="index % 2 === 0 ? 'reveal-right' : 'reveal-left'">
                  <span class="inline-block px-3 py-1 bg-gold/10 border border-gold/20 rounded text-gold text-[10px] font-bold tracking-widest mb-3">
                    {{ entry.year }}
                  </span>
                  
                  <div class="flex items-center gap-3 mb-3" :class="index % 2 === 0 ? 'md:flex-row-reverse' : ''">
                    <span class="text-xl drop-shadow-lg">{{ entry.emoji }}</span>
                    <h3 class="font-serif text-lg md:text-xl text-gold group-hover:text-gold transition-colors duration-500">
                      {{ entry.title }}
                    </h3>
                  </div>

                  <p class="font-sans text-gold/60 text-sm leading-relaxed max-w-sm italic opacity-80" :class="index % 2 === 0 ? 'md:ml-auto' : ''">
                    "{{ entry.description }}"
                  </p>
                </div>
              </div>

              <div class="hidden md:block md:w-1/2"></div>
            </div>
          </div>

          <div class="mt-24 text-center">
            <p class="font-serif text-gold/40 text-sm md:text-base italic">
              — Sejak saat itu, setiap langkah adalah milik bersama —
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>


<script setup lang="ts">
import { onMounted } from 'vue'

import { useInvitationConfig } from '../composables/useInvitationConfig'

const invitation = useInvitationConfig()
const storyEntries = invitation.story.entries

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) e.target.classList.add('visible')
      })
    },
    { threshold: 0.15 }
  )
  document.querySelectorAll('#story .reveal, #story .reveal-left, #story .reveal-right').forEach((el) =>
    observer.observe(el)
  )
})
</script>
