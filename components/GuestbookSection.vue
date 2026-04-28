<template>
  <section id="guestbook" class="relative py-24 md:py-32 overflow-hidden" style="background-color: var(--bg-dark)">
    <div class="max-w-3xl mx-auto px-6">
      <!-- Header -->
      <div class="text-center mb-16">
        <p class="font-sans text-gold/70 text-xs tracking-[0.5em] uppercase mb-4 reveal">
          {{ invitation.guestbook.sectionLabel }}
        </p>
        <h2 class="font-serif text-4xl md:text-5xl text-cream mb-4 reveal">
          {{ invitation.guestbook.title }}
        </h2>
        <div class="gold-divider max-w-xs mx-auto mb-6" />
        <p class="font-sans text-cream/50 text-sm reveal">
          {{ invitation.guestbook.description }}
        </p>
      </div>

      <!-- Form -->
      <div class="p-8 mb-12 reveal"
        style="background: linear-gradient(135deg, var(--gold-06) 0%, var(--navy-dark-90) 100%); border: 1px solid var(--gold-20);">
        <form @submit.prevent="submitMessage">
          <div class="mb-5">
            <label class="font-sans text-cream/70 text-xs tracking-widest uppercase mb-2 block">{{
              invitation.guestbook.nameLabel }}</label>
            <input v-model="form.name" type="text" :placeholder="invitation.guestbook.namePlaceholder" maxlength="60"
              required class="luxury-input w-full px-4 py-3 text-sm" />
          </div>

          <div class="mb-6">
            <label class="font-sans text-cream/70 text-xs tracking-widest uppercase mb-2 block">{{
              invitation.guestbook.messageLabel }}</label>
            <textarea v-model="form.message" :placeholder="invitation.guestbook.messagePlaceholder" rows="4"
              maxlength="300" required class="luxury-input w-full px-4 py-3 text-sm resize-none" />
          </div>

          <button type="submit" class="btn-gold w-full py-3 text-xs tracking-[0.2em] uppercase" :disabled="submitting">
            {{ submitting ? invitation.guestbook.sendingButtonLabel : `${invitation.guestbook.sendButtonLabel} ✦` }}
          </button>
        </form>
      </div>

      <!-- Messages list -->
<div class="space-y-4">
  <TransitionGroup name="message-list">
    <div 
      v-for="msg in messages" 
      :key="msg.id" 
      class="p-5 reveal"
      :class="{ 'visible': msg.isNew }" 
      style="background: rgba(255,255,255,0.03); border: 1px solid var(--gold-10); border-left: 2px solid var(--gold-40);"
    >
      <div class="flex items-start justify-between mb-2">
        <p class="font-serif text-gold text-base">{{ msg.name }}</p>
        <p class="font-sans text-cream/30 text-xs">{{ msg.date }}</p>
      </div>
      <p class="font-sans text-cream/70 text-sm leading-relaxed">{{ msg.message }}</p>
    </div>
  </TransitionGroup>
</div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { onMounted, nextTick, reactive, ref } from 'vue'

import { useInvitationConfig } from '../composables/useInvitationConfig'

const invitation = useInvitationConfig()

interface GuestMessage {
  id: string
  name: string
  message: string
  date: string
}

const form = reactive({
  name: '',
  message: '',
})

const submitting = ref(false)
const messages = ref<GuestMessage[]>([])

const STORAGE_KEY = invitation.guestbook.storageKey

function loadMessages() {
if (typeof window !== 'undefined') {
    try {
      const stored = localStorage.getItem(STORAGE_KEY)
      if (stored) messages.value = JSON.parse(stored)
    } catch (e) {
      console.error("Gagal load:", e)
    }
}
}

function saveMessages() {
  if (import.meta.client) {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(messages.value))
  }
}

// GuestbookSection.vue

async function submitMessage() {
  if (!form.name.trim() || !form.message.trim()) return

  submitting.value = true
  await new Promise((r) => setTimeout(r, 800))

  const msg: GuestMessage = {
    id: Date.now().toString(),
    name: form.name.trim(),
    message: form.message.trim(),
    date: new Date().toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' }),
  }

  messages.value.unshift(msg)
  saveMessages()

  await nextTick()

  // PERBAIKAN DI SINI: Targetkan hanya .reveal yang ada di dalam list pesan
  // Kita cari container pesan '.space-y-4' lalu ambil .reveal pertama di dalamnya
  const newMessageEntry = document.querySelector('.space-y-4 .reveal')
  if (newMessageEntry) {
    newMessageEntry.classList.add('visible')
  }

  form.name = ''
  form.message = ''
  submitting.value = false
}

onMounted(() => {
  loadMessages()

  // Berikan jeda 200ms biar Nuxt tenang dulu setelah hydration
  setTimeout(() => {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((e) => {
          if (e.isIntersecting) {
            e.target.classList.add('visible')
          }
        })
      },
      { threshold: 0.1 }
    )

    document.querySelectorAll('#guestbook .reveal').forEach((el) => {
      observer.observe(el)
    })
  }, 200)
})
</script>

<style scoped>
.reveal {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.8s cubic-bezier(0.4, 0, 0.2, 1), 
              transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Biar transisi antar list pesan lebih smooth saat unshift */
.message-list-move {
  transition: transform 0.5s ease;
}

.message-list-enter-active {
  transition: all 0.5s ease-out;
}

.message-list-enter-from {
  opacity: 0;
  transform: translateY(-30px);
}
</style>