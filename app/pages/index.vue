<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Qari Mushtaq Madni Nikah khawan & Registrar in Islamabad",
  category: "Wedding service",
  address: "G-11 Markaz, Islamabad, 43701, Pakistan",
  phone: "+92 305 6988236",
  link: "https://www.google.com/maps/place/Qari+Mushtaq+Madni+Nikah+khawan+%26+Registrar+in+Islamabad/data=!4m7!3m6!1s0x38df95ff64cda221:0x70e47a2f815d8383!8m2!3d33.6692937!4d73.0016032!16s%2Fg%2F11wr3lr6z4!19sChIJIaLNZP-V3zgRg4NdgS965HA?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  rating: 5,
  review_count: 4,
  lat: 33.6692937,
  lng: 73.0016032,
  reviews: [
    { name: "NatureHub", rating: 5, text: "I well know Allama Sardar Tanveer SB from this place. He is very polite, energetic, having well knowledge of Islam and a social person. His contributions for Islam and humanity are commendable. He is the person of nice, humble, welfare mind and safeer of Islam.", date: "June 2025" },
    { name: "Zeeshan Qureshi", rating: 5, text: "", date: "April 2026" },
    { name: "Asif Ali", rating: 5, text: "", date: "February 2026" },
    { name: "Muhammad Zeshan", rating: 5, text: "", date: "January 2025" }
  ],
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 4 }
}

const theme = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#064e3b'
}

useSeoMeta({
  title: `${business.title} | Wedding service in Islamabad`,
  description: "Professional Nikah khawan and Registrar services in G-11 Markaz, Islamabad. Highly rated wedding services committed to excellence."
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const formattedPhone = computed(() => business.phone.replace(/\s/g, ''))
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900" :style="theme">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-zinc-200">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="font-bold text-xl">{{ business.title }}</div>
        <div class="hidden md:flex gap-6 items-center">
          <a href="#about" class="text-sm hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm hover:text-(--brand)">Contact</a>
          <a :href="`tel:${formattedPhone}`" class="bg-(--brand) text-white px-4 py-2 rounded-sm text-sm hover:bg-(--brand-dark) transition-colors">Call Now</a>
        </div>
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" class="md:hidden border-t border-zinc-100 p-6 flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-6 py-16 md:py-24">
        <h1 class="text-4xl md:text-5xl font-bold tracking-tight mb-6">{{ business.title }}</h1>
        <p class="text-xl text-zinc-600 mb-8 max-w-2xl">Professional Nikah registration and wedding services located in G-11 Markaz, Islamabad.</p>
        <div class="flex gap-4">
          <a :href="`tel:${formattedPhone}`" class="bg-(--brand) text-white px-6 py-3 rounded-sm font-medium hover:bg-(--brand-dark) transition-colors">Call {{ business.phone }}</a>
          <a :href="business.link" target="_blank" class="border border-zinc-300 px-6 py-3 rounded-sm hover:bg-zinc-50 transition-colors">Get Directions</a>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-16">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">About Our Services</h2>
            <p class="text-lg leading-relaxed text-zinc-700">Providing dedicated Nikah khawan and legal registration services in Islamabad. We ensure your wedding ceremonies are conducted with professional care and deep knowledge of Islamic traditions.</p>
          </div>
          <div class="h-64 bg-zinc-200 rounded-sm flex items-center justify-center text-zinc-500">
            <UIcon name="i-lucide-scroll-text" class="size-16" />
          </div>
        </div>
      </section>

      <section id="reviews" class="max-w-7xl mx-auto px-6 py-16">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected reviews ({{ business.review_count }})</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="(review, idx) in business.reviews.slice(0, 4)" :key="idx" class="border border-zinc-200 p-6 rounded-sm">
            <div class="flex items-center gap-2 mb-4">
              <div class="font-semibold">{{ review.name }}</div>
              <div class="flex text-(--brand)">
                <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
            </div>
            <p v-if="review.text" class="text-zinc-600 whitespace-pre-line">{{ review.text }}</p>
            <div class="mt-4 text-sm text-zinc-400">{{ review.date }}</div>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-7xl mx-auto px-6 py-16 border-t border-zinc-100">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-8">Visit Us</h2>
            <div class="flex items-start gap-4 mb-4">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
              <p>{{ business.address }}</p>
            </div>
            <div class="flex items-center gap-4 mb-4">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
              <a :href="`tel:${formattedPhone}`" class="hover:text-(--brand)">{{ business.phone }}</a>
            </div>
            <a :href="business.link" target="_blank" class="inline-block mt-4 text-(--brand) font-semibold hover:underline">View on Google Maps</a>
          </div>
          <div class="h-80 w-full overflow-hidden rounded-sm">
            <iframe
              :src="`https://www.google.com/maps?q=${business.lat},${business.lng}&output=embed`"
              width="100%"
              height="100%"
              frameborder="0"
              style="border:0"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              title="Map location">
            </iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-zinc-900 text-zinc-400 py-12">
      <div class="max-w-7xl mx-auto px-6 text-center">
        <p class="font-bold text-white mb-2">{{ business.title }}</p>
        <p class="text-sm">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
