<template>
  <main class="relative bg-dark min-h-screen">
    <div 
      class="fixed inset-0 w-full h-full bg-center bg-cover z-0 pointer-events-none" 
      :style="{
        backgroundImage: `url('${invitation.hero.backgroundImage}')`,
      }" 
    />
    
    <div class="fixed inset-0 bg-navy-dark/60 z-10 pointer-events-none" />

    <div class="relative z-20">
      <HeroSection />
      <CountdownSection />
      <OurStorySection />
      <EventSection />
      <GallerySection />
      <GuestbookSection />
      <RsvpSection />

      <footer class="bg-navy-dark/80 backdrop-blur-md py-12 text-center border-t border-gold/20">
        <div class="gold-divider mb-8" />
        <p class="font-serif text-gold text-lg mb-2">{{ invitation.footer.namesLabel }}</p>
        <p class="font-sans text-cream/50 text-sm tracking-widest uppercase">
          {{ invitation.footer.subtitle }}
        </p>
        <p class="font-sans text-cream/30 text-xs mt-4">
          {{ invitation.footer.credit }}
        </p>
      </footer>
    </div>
  </main>
</template>

<script setup lang="ts">
import { useHead } from 'nuxt/app';

import { useInvitationConfig } from '../composables/useInvitationConfig';
import RsvpSection from '../components/RsvpSection.vue';
import GallerySection from '../components/GallerySection.vue';
import EventSection from '../components/EventSection.vue';
import OurStorySection from '../components/OurStorySection.vue';
import CountdownSection from '../components/CountdownSection.vue';
import HeroSection from '../components/HeroSection.vue';
import GuestbookSection from '../components/GuestbookSection.vue';

const invitation = useInvitationConfig()

useHead({
  title: invitation.meta.title,
})
</script>
