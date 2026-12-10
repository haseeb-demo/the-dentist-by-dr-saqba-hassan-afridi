<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Initial Business Data for SSR/Fallback
const staticData = {
  "longitude": 73.12718699999999,
  "title": "The dentist by Dr Saqba Hassan Afridi",
  "categories": ["Dental clinic", "Esthetics service"],
  "category": "Dental clinic",
  "address": "Police foundation 09, Block D Police Foundation, Islamabad, Pakistan",
  "phone": "+92 332 5440403",
  "review_count": 135,
  "review_rating": 4.7,
  "latitude": 33.565248,
  "longtitude": 73.12718699999999,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLdvm2UFOT-I99NeVLUjuq38x1Jg2F2J_WsDWnx-ttOQgMALfCpK_HpLy2qrfkzTJh-4pf1S7cFdtaql5ytYvqWR4nP_eCK_5kOtJ4dk3KIrcZBapFubGdaNgXe3J7FKs_uRwhcyTg=w408-h306-k-no",
  "timezone": "Asia/Karachi",
  "complete_address": {
    "borough": "Block D Police Foundation",
    "street": "Police foundation 09",
    "city": "Islamabad",
    "country": "PK"
  },
  "open_hours": {
    "Friday": ["10 AM–9 PM"],
    "Monday": ["10 AM–9 PM"],
    "Saturday": ["10 AM–9 PM"],
    "Sunday": ["9 AM–8:30 PM"],
    "Thursday": ["10 AM–9 PM"],
    "Tuesday": ["10 AM–9 PM"],
    "Wednesday": ["10 AM–9 PM"]
  },
  "user_reviews": [
    {
      "Name": "Abida Fayyaz",
      "Rating": 5,
      "text_original": "She is our family dr. Honest, Dedicated, Professional. In practise for last 16 years",
      "published_at": "2026-11-30T13:00:11.354984Z"
    },
    {
      "Name": "Bilal Paracha",
      "Rating": 5,
      "text_original": "This is the best dentist in Islamabad. The doctor Sahiba works very well and makes sure there is no pain.",
      "published_at": "2026-07-16T08:37:30.851297Z"
    }
  ]
}

const b = computed(() => live.value || staticData)

// Helpers
const cleanString = (val: any) => typeof val === 'string' ? val.trim() : ''
const formatPhone = (phone: string) => phone?.replace(/\s+/g, '')

// SEO & Meta
const siteTitle = `${b.value?.title} | Professional Dental Clinic in Islamabad`
const siteDescription = `The dentist by Dr Saqba Hassan Afridi offers professional dental and esthetics services in Islamabad. With 16+ years of experience, we provide pain-free expert care.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: siteTitle
})

useSeoMeta({
  description: siteDescription,
  ogTitle: siteTitle,
  ogDescription: siteDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    "@type": "Dentist",
    name: b.value?.title,
    address: {
      "@type": "PostalAddress",
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      "@type": "GeoCoordinates",
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    openingHours: [
      "Mo-Sa 10:00-21:00",
      "Su 09:00-20:30"
    ]
  })
])

// Mandatory OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// Mobile Menu State
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }

// Today's Hours Highlight
const todayName = ref<string | null>(null)
onMounted(() => {
  const date = new Date()
  todayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(date)
})

// Contact Form Logic
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} - Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:saqbahassan@gmail.com?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened with your message ready.'
  }, 400)
}

// Maps Helper
const mapsUrl = computed(() => {
  const addr = b.value?.address || b.value?.title
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  return ''
})

const navigation = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-teal-100 selection:text-teal-900"
    :style="{
      '--brand': '#0d9488',
      '--brand-dark': '#0f766e',
      '--brand-soft': '#f0fdfa',
      '--brand-ink': '#134e4a'
    }">
    
    <!-- Accessibility: Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-teal-600">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8" aria-label="Global">
        <div class="flex shrink-0 items-center">
          <a href="#" class="group flex items-center gap-2 text-xl font-bold tracking-tight text-teal-700">
            <span class="flex size-8 items-center justify-center rounded-lg bg-teal-600 text-white">
              <UIcon name="i-lucide-tooth" class="size-5" />
            </span>
            <span class="hidden sm:inline">The Dentist</span>
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden lg:flex lg:gap-x-8">
          <a v-for="item in navigation" :key="item.name" :href="item.href" 
            class="text-sm font-semibold text-slate-600 transition-colors hover:text-teal-600">
            {{ item.name }}
          </a>
        </div>

        <div class="flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${formatPhone(b.phone)}`" 
            class="hidden rounded-full bg-teal-600 px-5 py-2.5 text-sm font-semibold text-white shadow-sm transition-all hover:bg-teal-700 hover:shadow-md focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-teal-600 sm:block">
            Call Clinic
          </a>
          
          <button type="button" @click="toggleMenu" class="inline-flex items-center justify-center rounded-md p-2 text-slate-700 hover:bg-slate-100 lg:hidden"
            :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-150 ease-out"
        enter-from-class="translate-y-[-10px] opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-100 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-[-10px] opacity-0"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden border-t border-slate-50 bg-white">
          <div class="space-y-1 px-4 pt-2 pb-6">
            <a v-for="item in navigation" :key="item.name" :href="item.href" @click="isMenuOpen = false"
              class="block rounded-lg px-3 py-4 text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-700">
              {{ item.name }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-50 pt-16 pb-24 sm:pt-24 sm:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="max-w-xl">
              <UBadge color="teal" variant="soft" class="mb-6 rounded-full px-3 py-1 text-sm">
                Professional Dental Care since 2010
              </UBadge>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
                {{ b?.title }}
              </h1>
              <p class="mt-6 text-pretty text-lg leading-8 text-slate-600">
                Experience pain-free dental treatments with Islamabad's highly recommended dental expert. Specializing in family dentistry and esthetics for over 16 years.
              </p>
              <div class="mt-10 flex flex-wrap items-center gap-4">
                <a href="#contact" class="rounded-xl bg-teal-600 px-8 py-4 text-center font-bold text-white shadow-lg transition-all hover:bg-teal-700 hover:shadow-teal-100 focus-visible:outline-teal-600 grow sm:grow-0">
                  Book Appointment
                </a>
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="rounded-xl border border-slate-200 bg-white px-8 py-4 text-center font-bold text-slate-700 transition-all hover:bg-slate-50 grow sm:grow-0">
                  Get Directions
                </a>
              </div>
              
              <div v-if="b?.review_rating" class="mt-8 flex items-center gap-4">
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-slate-900">{{ b.review_rating }} / 5.0</span>
                <span class="text-sm text-slate-500">Based on {{ b.review_count }} verified reviews</span>
              </div>
            </div>
            
            <div class="relative lg:block">
              <div class="aspect-4/3 overflow-hidden rounded-3xl bg-slate-200 shadow-2xl shadow-teal-900/10">
                <img :src="b?.thumbnail" 
                  alt="Dental clinic environment" 
                  class="size-full object-cover" 
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
              </div>
              <div class="absolute -bottom-6 -left-6 rounded-2xl bg-white p-6 shadow-xl sm:block hidden">
                <div class="flex items-center gap-4">
                  <div class="flex size-12 items-center justify-center rounded-full bg-teal-100 text-teal-600">
                    <UIcon name="i-lucide-shield-check" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">Sterilized & Safe</p>
                    <p class="text-xs text-slate-500">Highest clinical standards</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-teal-900 py-10 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <dl class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <dt class="text-sm font-medium text-teal-200 uppercase tracking-wider">Expertise</dt>
              <dd class="mt-2 text-3xl font-bold">16+ Years</dd>
            </div>
            <div class="text-center">
              <dt class="text-sm font-medium text-teal-200 uppercase tracking-wider">Location</dt>
              <dd class="mt-2 text-xl font-bold">Islamabad</dd>
            </div>
            <div class="text-center">
              <dt class="text-sm font-medium text-teal-200 uppercase tracking-wider">Rating</dt>
              <dd class="mt-2 text-3xl font-bold">4.7 Star</dd>
            </div>
            <div class="text-center">
              <dt class="text-sm font-medium text-teal-200 uppercase tracking-wider">Daily Hours</dt>
              <dd class="mt-2 text-xl font-bold">Open Daily</dd>
            </div>
          </dl>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col gap-12 lg:flex-row lg:items-center">
            <div class="flex-1 space-y-6">
              <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">Expert Care from Dr. Saqba Hassan Afridi</h2>
              <p class="text-lg leading-relaxed text-slate-600">
                Dr. Saqba Hassan Afridi is a dedicated and highly professional dentist serving the Islamabad and Rawalpindi community. Known as a trusted family doctor, she has built a reputation for providing gentle, honest, and high-quality dental care.
              </p>
              <p class="text-lg leading-relaxed text-slate-600">
                Our clinic in Block D, Police Foundation is designed to provide a clean and welcoming environment. We prioritize patient comfort above all else, ensuring that every visit is as pain-free as possible.
              </p>
              <ul class="grid grid-cols-1 gap-4 sm:grid-cols-2">
                <li v-for="feature in ['Honest Consultations', 'Pain-Free Dentistry', 'Modern Equipment', 'Dedicated Patient Care']" :key="feature"
                  class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600" />
                  <span class="font-medium">{{ feature }}</span>
                </li>
              </ul>
            </div>
            <div class="flex-1 rounded-3xl bg-slate-100 p-8 lg:p-12">
              <h3 class="mb-6 text-xl font-bold text-teal-900">Why Patients Choose Us</h3>
              <div class="space-y-6">
                <blockquote class="relative border-l-4 border-teal-500 pl-6 italic text-slate-700">
                  "The doctor Sahiba works very well and makes sure there is no pain. If you live anywhere in Islamabad or Rawalpindi, I 100% recommend this dentist."
                  <footer class="mt-2 text-sm font-bold not-italic text-slate-900">— Bilal Paracha</footer>
                </blockquote>
                <blockquote class="relative border-l-4 border-teal-500 pl-6 italic text-slate-700">
                  "Doctor is super professional and the environment is really clean!"
                  <footer class="mt-2 text-sm font-bold not-italic text-slate-900">— Nabeel Imdad</footer>
                </blockquote>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">Our Dental & Esthetics Services</h2>
          <p class="mx-auto mt-4 max-w-2xl text-slate-600">Comprehensive dental solutions tailored to your individual needs and aesthetic goals.</p>
          
          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="svc in [
              { title: 'General Dentistry', desc: 'Routine checkups, cleanings, and preventative care for the whole family.', icon: 'i-lucide-smile' },
              { title: 'Esthetic Services', desc: 'Enhance your smile with our professional aesthetic and cosmetic treatments.', icon: 'i-lucide-sparkles' },
              { title: 'Pain-Free Extractions', desc: 'Careful and gentle tooth removals using the latest techniques to minimize discomfort.', icon: 'i-lucide-activity' },
              { title: 'Restorative Care', desc: 'High-quality fillings, crowns, and bridges to restore function and beauty.', icon: 'i-lucide-layers' },
              { title: 'Children\'s Dentistry', desc: 'A friendly and safe environment for our youngest patients\' first dental visits.', icon: 'i-lucide-baby' },
              { title: 'Emergency Visits', desc: 'Prompt care for toothaches, accidents, and urgent dental concerns.', icon: 'i-lucide-clock' }
            ]" :key="svc.title" class="group relative rounded-2xl bg-white p-8 shadow-sm transition-all hover:-translate-y-1 hover:shadow-md">
              <div class="mb-6 flex size-12 items-center justify-center rounded-xl bg-teal-50 text-teal-600 group-hover:bg-teal-600 group-hover:text-white transition-colors">
                <UIcon :name="svc.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ svc.title }}</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">{{ svc.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-end justify-between gap-4 md:flex-row md:items-center">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">What Our Patients Say</h2>
              <p class="mt-2 text-slate-600">Join over 135+ satisfied patients who trust us with their dental health.</p>
            </div>
            <div class="flex items-center gap-2 rounded-full bg-slate-50 px-4 py-2 ring-1 ring-slate-200">
              <UIcon name="i-lucide-google" class="size-5 text-slate-400" />
              <span class="text-sm font-bold text-slate-900">4.7/5 Average Rating</span>
            </div>
          </div>

          <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in b?.user_reviews?.slice(0, 6)" :key="review.review_id || review.Name" 
              class="flex flex-col rounded-2xl border border-slate-100 bg-white p-6 shadow-sm">
              <div class="flex items-center gap-4">
                <div class="size-10 shrink-0 overflow-hidden rounded-full bg-teal-100 text-teal-700 flex items-center justify-center font-bold">
                  {{ review.Name?.[0] }}
                </div>
                <div>
                  <p class="text-sm font-bold text-slate-900">{{ review.Name }}</p>
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" v-for="i in (review.Rating || 5)" :key="i" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="mt-6 flex-1 text-sm leading-relaxed text-slate-600 line-clamp-6 italic">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Today's Hours & Location -->
      <section id="location" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <div class="space-y-8">
              <h2 class="text-3xl font-bold text-slate-900">Visit Our Clinic</h2>
              <div class="rounded-2xl bg-white p-8 shadow-sm">
                <div class="flex items-start gap-4">
                  <div class="flex size-10 items-center justify-center rounded-full bg-teal-50 text-teal-600">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Clinic Address</h3>
                    <p class="mt-1 text-slate-600 leading-relaxed">{{ b?.address }}</p>
                    <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="mt-4 inline-flex items-center gap-2 text-sm font-bold text-teal-600 hover:text-teal-700">
                      Open in Google Maps <UIcon name="i-lucide-external-link" class="size-4" />
                    </a>
                  </div>
                </div>
                
                <hr class="my-8 border-slate-100" />
                
                <div class="flex items-start gap-4">
                  <div class="flex size-10 items-center justify-center rounded-full bg-teal-50 text-teal-600">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div class="w-full">
                    <h3 class="font-bold text-slate-900 mb-4">Opening Hours</h3>
                    <div class="grid grid-cols-2 gap-y-2 text-sm">
                      <template v-for="(hours, day) in b?.open_hours" :key="day">
                        <span :class="['font-medium', todayName === day ? 'text-teal-600 font-bold' : 'text-slate-500']">{{ day }}</span>
                        <span :class="['text-right', todayName === day ? 'text-teal-600 font-bold' : 'text-slate-700']">{{ hours?.[0] || 'Closed' }}</span>
                      </template>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="overflow-hidden rounded-3xl bg-slate-200 shadow-sm min-h-[400px]">
              <iframe v-if="mapEmbedUrl" 
                :src="mapEmbedUrl" 
                class="size-full border-0 grayscale hover:grayscale-0 transition-all duration-500" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
              <div v-else class="flex size-full items-center justify-center p-12 text-center text-slate-500">
                <p>Location map currently unavailable. Please use the address listed.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-4xl rounded-3xl border border-slate-100 bg-white p-8 shadow-xl sm:p-12">
            <div class="grid gap-12 lg:grid-cols-2">
              <div>
                <h2 class="text-3xl font-bold text-slate-900">Get in Touch</h2>
                <p class="mt-4 text-slate-600 leading-relaxed">
                  Have a question or want to schedule an appointment? Fill out the form or use our direct contact details.
                </p>
                
                <div class="mt-10 space-y-6">
                  <div v-if="b?.phone" class="flex items-center gap-4">
                    <div class="flex size-10 items-center justify-center rounded-full bg-teal-50 text-teal-600">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs font-bold text-teal-600 uppercase tracking-widest">Call Us</p>
                      <a :href="`tel:${formatPhone(b.phone)}`" class="text-lg font-bold text-slate-900 hover:text-teal-600">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="flex size-10 items-center justify-center rounded-full bg-teal-50 text-teal-600">
                      <UIcon name="i-lucide-mail" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs font-bold text-teal-600 uppercase tracking-widest">Email Us</p>
                      <p class="text-lg font-bold text-slate-900">saqbahassan@gmail.com</p>
                    </div>
                  </div>
                </div>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-bold text-slate-700 mb-1">Your Name *</label>
                  <input v-model="form.name" id="name" type="text" required maxlength="100" autocomplete="name"
                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition-all focus:bg-white focus:ring-2 focus:ring-teal-600 focus:outline-hidden" />
                </div>
                
                <div class="grid gap-4 sm:grid-cols-2">
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-1">Email Address *</label>
                    <input v-model="form.email" id="email" type="email" required maxlength="254" autocomplete="email"
                      class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition-all focus:bg-white focus:ring-2 focus:ring-teal-600 focus:outline-hidden" />
                  </div>
                  <div>
                    <label for="phone" class="block text-sm font-bold text-slate-700 mb-1">Phone Number</label>
                    <input v-model="form.phone" id="phone" type="tel" maxlength="30" autocomplete="tel"
                      class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition-all focus:bg-white focus:ring-2 focus:ring-teal-600 focus:outline-hidden" />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-1">Message *</label>
                  <textarea v-model="form.message" id="message" required rows="4" maxlength="2000"
                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition-all focus:bg-white focus:ring-2 focus:ring-teal-600 focus:outline-hidden"></textarea>
                </div>

                <div v-if="formStatus === 'success' || formStatus === 'error'" class="rounded-lg p-4 text-sm font-medium animate-in fade-in slide-in-from-top-2"
                  :class="formStatus === 'success' ? 'bg-green-50 text-green-800' : 'bg-red-50 text-red-800'"
                  role="alert" aria-live="polite">
                  {{ formFeedback }}
                </div>

                <button type="submit" :disabled="formStatus === 'sending'"
                  class="w-full rounded-xl bg-teal-600 py-4 font-bold text-white shadow-lg transition-all hover:bg-teal-700 disabled:opacity-70">
                  <span v-if="formStatus === 'sending'">Opening Mail App...</span>
                  <span v-else>Open Message in Email App</span>
                </button>
                <p class="text-center text-xs text-slate-400 mt-2">This form opens your email app with your message ready to send.</p>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="bg-slate-50 py-24">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-center text-3xl font-bold text-slate-900">Frequently Asked Questions</h2>
          <div class="mt-12 space-y-4">
            <UAccordion :items="[
              { label: 'Where is the clinic located?', content: `We are located at ${b?.address}. Easily accessible within Islamabad.` },
              { label: 'What are the opening hours?', content: 'We are open Monday through Saturday from 10:00 AM to 9:00 PM, and on Sunday from 9:00 AM to 8:30 PM.' },
              { label: 'Do you offer pain-free treatments?', content: 'Yes, Dr. Saqba Hassan Afridi is highly recommended for pain-free dentistry, ensuring maximum comfort for all procedures.' },
              { label: 'How can I book an appointment?', content: 'You can book by calling us directly at ' + b?.phone + ' or by using the contact form above.' },
              { label: 'What payment methods do you accept?', content: 'We primarily accept cash. For other digital payment options, please enquire at the reception.' }
            ]" variant="ghost" size="lg" color="teal" />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white pt-16 pb-24 lg:pb-16 border-t border-slate-100">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="space-y-6">
            <a href="#" class="flex items-center gap-2 text-xl font-bold text-teal-700">
              <UIcon name="i-lucide-tooth" class="size-6" />
              <span>The Dentist</span>
            </a>
            <p class="text-sm text-slate-500 leading-relaxed">
              Dr. Saqba Hassan Afridi provides professional dental care and esthetic services with a patient-first approach. Serving families in Islamabad for over a decade.
            </p>
          </div>
          
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm text-slate-500">
              <li v-for="item in navigation" :key="item.name">
                <a :href="item.href" class="hover:text-teal-600">{{ item.name }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Location</h4>
            <p class="text-sm text-slate-500 leading-relaxed">
              {{ b?.address }}<br />
              {{ b?.complete_address?.city }}, {{ b?.complete_address?.country }}
            </p>
            <p v-if="b?.phone" class="mt-4 text-sm font-bold text-slate-900">{{ b.phone }}</p>
          </div>
          
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Clinic Status</h4>
            <p class="text-sm text-slate-500">Open Daily</p>
            <p class="mt-1 text-sm text-slate-500">10:00 AM – 09:00 PM</p>
            <div class="mt-6 flex gap-4">
              <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="flex size-10 items-center justify-center rounded-full bg-slate-50 text-slate-400 hover:bg-teal-50 hover:text-teal-600 transition-colors">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
            </div>
          </div>
        </div>
        
        <div class="mt-16 pt-8 border-t border-slate-100 flex flex-col md:flex-row items-center justify-between gap-4 text-xs text-slate-400">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
          <p>Professional Dental Services in Islamabad, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 inset-x-0 z-50 p-4 lg:hidden md:hidden pb-[env(safe-area-inset-bottom)] pointer-events-none">
      <div class="flex gap-2 pointer-events-auto">
        <a v-if="b?.phone" :href="`tel:${formatPhone(b.phone)}`" 
          class="flex-1 flex items-center justify-center gap-2 rounded-2xl bg-teal-600 py-4 font-bold text-white shadow-xl">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Clinic
        </a>
        <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" 
          class="flex-1 flex items-center justify-center gap-2 rounded-2xl bg-white py-4 font-bold text-teal-600 shadow-xl border border-teal-50">
          <UIcon name="i-lucide-navigation" class="size-5" />
          Navigate
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth scroll with consideration for sticky header */
:root {
  scroll-padding-top: 5rem;
}
</style>
