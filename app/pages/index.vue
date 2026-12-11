<script setup lang="ts">
/**
 * Business Landing Page for: The dentist by Dr Saqba Hassan Afridi
 * Sector: Dental Clinic & Esthetics
 * Location: Islamabad, Pakistan
 */

import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  definePageMeta, 
  defineOgImage,
  useSchemaOrg,
  defineLocalBusiness,
  defineWebPage,
  defineWebSite
} from '#imports'

// Technical Setup
definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback data (same as JSON provided)
const staticData = {
  "title": "The dentist by Dr Saqba Hassan Afridi",
  "category": "Dental clinic",
  "categories": ["Dental clinic", "Esthetics service"],
  "address": "Police foundation 09, Block D Police Foundation, Islamabad, Pakistan",
  "phone": "+92 332 5440403",
  "review_count": 135,
  "review_rating": 4.7,
  "latitude": 33.565248,
  "longitude": 73.12718699999999,
  "longtitude": 73.12718699999999,
  "timezone": "Asia/Karachi",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLdvm2UFOT-I99NeVLUjuq38x1Jg2F2J_WsDWnx-ttOQgMALfCpK_HpLy2qrfkzTJh-4pf1S7cFdtaql5ytYvqWR4nP_eCK_5kOtJ4dk3KIrcZBapFubGdaNgXe3J7FKs_uRwhcyTg=w408-h306-k-no",
  "open_hours": {
    "Monday": ["10 AM–9 PM"],
    "Tuesday": ["10 AM–9 PM"],
    "Wednesday": ["10 AM–9 PM"],
    "Thursday": ["10 AM–9 PM"],
    "Friday": ["10 AM–9 PM"],
    "Saturday": ["10 AM–9 PM"],
    "Sunday": ["9 AM–8:30 PM"]
  },
  "user_reviews": [
    {
      "Name": "Abida Fayyaz",
      "Rating": 5,
      "text_original": "She is our family dr. Honest, Dedicated, Professional. In practice for last 16 years.",
      "published_at": "2026-11-30T13:00:11.354984Z"
    },
    {
      "Name": "Bilal Paracha",
      "Rating": 5,
      "text_original": "This is the best dentist in Islamabad. The doctor Sahiba (Saqba baji) works very well and makes sure there is no pain.",
      "published_at": "2026-07-16T08:37:30.851297Z"
    },
    {
      "Name": "Nabeel Imdad",
      "Rating": 5,
      "text_original": "I had an amazing experience here! Doctor is super professional and the environment is really clean!",
      "published_at": "2026-06-04T06:57:13.393311Z"
    }
  ]
}

const b = computed(() => live.value || staticData)

// Utilities
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

function safeArr<T>(arr: unknown): T[] {
  return Array.isArray(arr) ? (arr as T[]) : []
}

/**
 * STATE & INTERACTION
 */
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: b.value?.timezone || 'UTC' 
    })
    todayDay.value = formatter.format(new Date())
  } catch {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

/**
 * COMPUTED PROPERTIES
 */
const businessName = computed(() => clean(b.value?.title) || 'The Dentist')
const contactEmail = computed(() => safeArr<string>(b.value?.emails)?.[0] || '')
const phoneNumber = computed(() => clean(b.value?.phone))
const fullAddress = computed(() => clean(b.value?.address))
const coords = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  return (typeof lat === 'number' && typeof lng === 'number') ? { lat, lng } : null
})

const mapsUrl = computed(() => {
  if (coords.value) return `https://www.google.com/maps/search/?api=1&query=${coords.value.lat},${coords.value.lng}`
  if (fullAddress.value) return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
  return ''
})

const navLinks = computed(() => {
  const links = [
    { name: 'About', href: '#about' },
    { name: 'Services', href: '#services' }
  ]
  if (safeArr(b.value?.user_reviews).length > 0) links.push({ name: 'Reviews', href: '#reviews' })
  links.push({ name: 'Location', href: '#location' })
  links.push({ name: 'Contact', href: '#contact' })
  return links
})

/**
 * SEO & OG
 */
useSeoMeta({
  title: `${businessName.value} | Dental Clinic & Esthetics in Islamabad`,
  description: `Professional dental care by Dr. Saqba Hassan Afridi. Specializing in family dentistry and esthetics service in Police Foundation, Islamabad. Over ${b.value?.review_count || 100}+ positive reviews.`,
  ogTitle: `${businessName.value} - Professional Dentist in Islamabad`,
  ogDescription: `Expert dental and esthetics services in Islamabad. Pain-free treatment and professional family dentistry.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineWebPage(),
  defineWebSite({ name: businessName.value }),
  defineLocalBusiness({
    "@type": "Dentist",
    name: businessName.value,
    address: {
      "@type": "PostalAddress",
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: b.value?.phone || '',
    review: {
      "@type": "AggregateRating",
      ratingValue: b.value?.review_rating || 4.7,
      reviewCount: b.value?.review_count || 135
    },
    geo: coords.value ? {
      "@type": "GeoCoordinates",
      latitude: coords.value.lat,
      longitude: coords.value.lng
    } : undefined
  })
])

/**
 * FORM HANDLING
 */
function handleContactSubmit() {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = contactEmail.value || 'dentistsaqba@example.com' // Fallback for encoding
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // Non-blocking interaction
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 500)
}

/**
 * ASSET FALLBACKS
 */
const heroImage = "https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=2070&auto=format&fit=crop" // Professional dental office stock
const fallbackThumbnail = b.value?.thumbnail || heroImage

</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-teal-100 selection:text-teal-900"
       style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:rounded-md focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white shadow-sm">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 line-clamp-1">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" 
                   class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6 py-2.5 rounded-full font-semibold shadow-sm transition-all active:scale-95">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMobileMenuOpen = !isMobileMenuOpen" 
                class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors"
                aria-label="Toggle menu" :aria-expanded="isMobileMenuOpen">
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMobileMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-6 space-y-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             @click="isMobileMenuOpen = false"
             class="block py-3 text-lg font-medium text-slate-700 border-b border-slate-50 last:border-0">
            {{ link.name }}
          </a>
          <div class="pt-4 flex flex-col gap-3">
            <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" block size="xl" class="bg-(--brand) text-white rounded-xl">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative min-h-[85dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img :src="heroImage" alt="Modern Dental Clinic" 
               class="w-full h-full object-cover grayscale-[0.2]" 
               fetchpriority="high" loading="eager" decoding="async"
               referrerpolicy="no-referrer" />
          <div class="absolute inset-0 bg-linear-to-r from-white via-white/95 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
          <div class="max-w-2xl animate-in fade-in slide-in-from-bottom-8 duration-1000">
            <UBadge v-if="b?.category" variant="subtle" size="lg" class="mb-6 bg-teal-50 text-teal-700 ring-1 ring-teal-200 uppercase tracking-widest px-3">
              {{ b.category }}
            </UBadge>
            
            <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 leading-[1.1] mb-6 text-balance">
              Professional Dental Care with a <span class="text-(--brand-ink)">Personal Touch</span>
            </h1>
            
            <p class="text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
              Trust Dr. Saqba Hassan Afridi for comprehensive dental solutions in Islamabad. From routine checkups to esthetic transformations, we ensure a pain-free and comfortable experience.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" size="xl" 
                       class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 rounded-full shadow-lg hover:shadow-teal-100 transition-all font-bold">
                Book Consultation
              </UButton>
              <UButton v-if="mapsUrl" :to="mapsUrl" target="_blank" size="xl" variant="ghost"
                       class="text-slate-700 hover:bg-slate-50 border-2 border-slate-200 px-8 h-14 rounded-full font-bold">
                Get Directions
              </UButton>
            </div>

            <!-- Trust Markers -->
            <div class="mt-12 flex items-center gap-6 border-t border-slate-100 pt-8">
              <div v-if="b?.review_rating" class="flex flex-col">
                <div class="flex items-center gap-1 text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star'" 
                         class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold mt-1 text-slate-500">{{ b.review_rating }} Rating ({{ b.review_count }} Reviews)</span>
              </div>
              <div class="h-10 w-px bg-slate-100"></div>
              <div class="flex flex-col">
                <span class="text-lg font-bold text-slate-900">16+ Years</span>
                <span class="text-sm text-slate-500">Clinical Expertise</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Our Expertise</h2>
            <p class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Comprehensive Care for Your Smile</p>
            <p class="text-slate-600 leading-relaxed">We combine years of experience with modern technology to provide clinical excellence across all dental disciplines.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 hover:shadow-md transition-all group">
              <div class="size-14 bg-teal-50 rounded-2xl flex items-center justify-center text-(--brand) mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-sparkles" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Esthetic Services</h3>
              <p class="text-slate-600 mb-6">Transform your confidence with our smile design, whitening, and cosmetic restoration services tailored to your features.</p>
              <ul class="space-y-3">
                <li class="flex items-center gap-2 text-sm text-slate-500"><UIcon name="i-lucide-check" class="text-teal-500" /> Professional Whitening</li>
                <li class="flex items-center gap-2 text-sm text-slate-500"><UIcon name="i-lucide-check" class="text-teal-500" /> Composite Veneers</li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 hover:shadow-md transition-all group">
              <div class="size-14 bg-teal-50 rounded-2xl flex items-center justify-center text-(--brand) mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-users" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Family Dentistry</h3>
              <p class="text-slate-600 mb-6">As a trusted family clinic, we provide gentle dental care for all ages, from children's first checkups to senior oral health.</p>
              <ul class="space-y-3">
                <li class="flex items-center gap-2 text-sm text-slate-500"><UIcon name="i-lucide-check" class="text-teal-500" /> Routine Checkups</li>
                <li class="flex items-center gap-2 text-sm text-slate-500"><UIcon name="i-lucide-check" class="text-teal-500" /> Preventative Care</li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 hover:shadow-md transition-all group">
              <div class="size-14 bg-teal-50 rounded-2xl flex items-center justify-center text-(--brand) mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-heart-pulse" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Emergency Care</h3>
              <p class="text-slate-600 mb-6">Experience pain-free treatments for dental emergencies. We prioritize comfort and efficient recovery in urgent situations.</p>
              <ul class="space-y-3">
                <li class="flex items-center gap-2 text-sm text-slate-500"><UIcon name="i-lucide-check" class="text-teal-500" /> Pain Management</li>
                <li class="flex items-center gap-2 text-sm text-slate-500"><UIcon name="i-lucide-check" class="text-teal-500" /> Same-day Appointments</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" v-if="safeArr(b?.user_reviews).length > 0" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-8">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Patient Testimonials</h2>
              <p class="text-3xl md:text-4xl font-bold text-slate-900">Trusted by the Community</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 px-6 py-4 rounded-2xl border border-slate-100">
              <span class="text-3xl font-black text-slate-900">{{ b.review_rating }}</span>
              <div>
                <div class="flex text-yellow-400"><UIcon name="i-lucide-star" class="fill-current" v-for="i in 5" :key="i" /></div>
                <span class="text-sm font-medium text-slate-500">Based on {{ b.review_count }} reviews</span>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, idx) in safeArr<any>(b.user_reviews).slice(0, 6)" :key="idx" 
                 class="bg-white p-8 rounded-3xl border border-slate-100 flex flex-col shadow-xs hover:shadow-lg transition-all duration-300">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" 
                         :text="review.Name?.charAt(0)"
                         class="ring-2 ring-slate-50 shadow-sm" />
                <div>
                  <h4 class="font-bold text-slate-900">{{ review.Name || 'Verified Patient' }}</h4>
                  <div class="flex text-yellow-400 size-3 mt-1">
                    <UIcon name="i-lucide-star" class="fill-current" v-for="i in (review.Rating || 5)" :key="i" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-600 leading-relaxed italic text-pretty line-clamp-6 grow">
                "{{ review.text_original || review.Description }}"
              </blockquote>
              <div v-if="review.published_at" class="mt-6 pt-6 border-t border-slate-50 flex justify-between items-center">
                <span class="text-xs font-semibold text-slate-400 uppercase tracking-wider">
                  {{ new Date(review.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) }}
                </span>
                <UIcon name="i-lucide-quote" class="size-6 text-slate-100" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Business Highlights / Mid-CTA -->
      <section class="py-20 bg-(--brand-ink) text-white overflow-hidden relative">
        <div class="absolute top-0 right-0 size-96 bg-white/5 rounded-full -translate-y-1/2 translate-x-1/2"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-2 items-center gap-16">
            <div>
              <h2 class="text-4xl md:text-5xl font-bold mb-8 leading-tight">Ready for a Healthier, <br>Brighter Smile?</h2>
              <p class="text-teal-100 text-lg mb-10 text-pretty">
                Join our family of satisfied patients in Islamabad. We're currently accepting new patients for general and esthetic dental services.
              </p>
              <div class="flex flex-wrap gap-4">
                <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" size="xl"
                         class="bg-white text-(--brand-ink) hover:bg-teal-50 px-10 rounded-full font-black shadow-xl">
                  Call {{ phoneNumber }}
                </UButton>
                <UButton href="#contact" variant="ghost" size="xl"
                         class="text-white hover:bg-white/10 px-10 rounded-full font-bold border border-white/20">
                  Send Message
                </UButton>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="bg-white/10 backdrop-blur-md p-8 rounded-3xl border border-white/10 text-center">
                <span class="block text-4xl font-black mb-2">4.7</span>
                <span class="text-sm font-medium uppercase tracking-widest text-teal-200">Patient Rating</span>
              </div>
              <div class="bg-white/10 backdrop-blur-md p-8 rounded-3xl border border-white/10 text-center">
                <span class="block text-4xl font-black mb-2">135+</span>
                <span class="text-sm font-medium uppercase tracking-widest text-teal-200">Reviews</span>
              </div>
              <div class="bg-white/10 backdrop-blur-md p-8 rounded-3xl border border-white/10 text-center">
                <span class="block text-4xl font-black mb-2">16y</span>
                <span class="text-sm font-medium uppercase tracking-widest text-teal-200">Expertise</span>
              </div>
              <div class="bg-white/10 backdrop-blur-md p-8 rounded-3xl border border-white/10 text-center">
                <span class="block text-4xl font-black mb-2">7d</span>
                <span class="text-sm font-medium uppercase tracking-widest text-teal-200">Open Weekly</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Details: Hours & Location -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Clinical Hours</h2>
              <div class="bg-slate-50 rounded-3xl p-8 border border-slate-100">
                <div v-for="(hours, day) in b.open_hours" :key="day" 
                     class="flex items-center justify-between py-4 border-b border-slate-200 last:border-0"
                     :class="{ 'text-(--brand-ink) font-bold bg-white -mx-4 px-4 rounded-xl shadow-xs': todayDay === day }">
                  <span class="flex items-center gap-3">
                    <UIcon :name="todayDay === day ? 'i-lucide-calendar-check' : 'i-lucide-calendar'" class="size-5" />
                    {{ day }}
                  </span>
                  <div class="text-right">
                    <span v-for="range in safeArr(hours)" :key="range" class="block">{{ range }}</span>
                  </div>
                </div>
                <div class="mt-8 p-4 bg-white rounded-2xl border border-slate-200 flex items-center gap-3 text-sm text-slate-600">
                  <UIcon name="i-lucide-info" class="size-5 text-teal-500" />
                  <p>Sunday hours are slightly different. Appointments recommended for all sessions.</p>
                </div>
              </div>
            </div>

            <!-- Location -->
            <div class="flex flex-col">
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Find Us</h2>
              <div class="flex-1 bg-slate-100 rounded-3xl overflow-hidden min-h-[400px] relative shadow-inner">
                <!-- Fallback Map Link UI if no real embed logic is safe without keys -->
                <div class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center" v-if="coords">
                   <div class="size-20 bg-white rounded-full flex items-center justify-center shadow-lg mb-4 text-(--brand)">
                     <UIcon name="i-lucide-map-pin" class="size-10" />
                   </div>
                   <p class="font-bold text-slate-900 mb-2">{{ fullAddress }}</p>
                   <p class="text-slate-500 mb-6 text-sm">Police Foundation, Block D, Islamabad</p>
                   <UButton :to="mapsUrl" target="_blank" size="xl" class="bg-(--brand) text-white rounded-full px-10">
                     Open in Google Maps
                   </UButton>
                </div>
              </div>
              <div class="mt-8 flex gap-6">
                <div class="flex-1 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                  <span class="block text-xs font-bold uppercase text-slate-400 mb-2">Phone Support</span>
                  <a :href="`tel:${phoneNumber}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ phoneNumber }}</a>
                </div>
                <div class="flex-1 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                  <span class="block text-xs font-bold uppercase text-slate-400 mb-2">Area</span>
                  <span class="text-xl font-bold text-slate-900">Islamabad, PK</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-4xl font-bold text-slate-900 mb-6">Get in Touch</h2>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                Have a question or want to book an appointment? Use the form to send us an enquiry, or call us directly. We look forward to seeing you at the clinic.
              </p>
              
              <div class="space-y-8">
                <div class="flex gap-6 items-start">
                  <div class="size-12 bg-white rounded-2xl flex items-center justify-center shadow-sm text-(--brand)">
                    <UIcon name="i-lucide-phone-call" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Direct Call</h4>
                    <p class="text-slate-600 mb-2">Instant support and booking</p>
                    <a :href="`tel:${phoneNumber}`" class="text-xl font-bold text-(--brand-ink)">{{ phoneNumber }}</a>
                  </div>
                </div>

                <div v-if="fullAddress" class="flex gap-6 items-start">
                  <div class="size-12 bg-white rounded-2xl flex items-center justify-center shadow-sm text-(--brand)">
                    <UIcon name="i-lucide-map" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Visit Us</h4>
                    <p class="text-slate-600">{{ fullAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-10 rounded-[2.5rem] shadow-xl shadow-slate-200/50 border border-slate-100">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8 text-sm">Fill out the form and it will open your email app.</p>
              
              <form @submit.prevent="handleContactSubmit" class="space-y-5">
                <!-- Honeypot -->
                <input type="text" v-model="contactForm.website" name="website" class="hidden" aria-hidden="true" tabindex="-1">
                
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700 ml-1">Full Name *</label>
                    <input id="name" type="text" v-model="contactForm.name" required maxlength="100"
                           class="w-full px-5 py-4 bg-slate-50 border-0 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all outline-hidden text-slate-900"
                           placeholder="John Doe">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700 ml-1">Email Address *</label>
                    <input id="email" type="email" v-model="contactForm.email" required maxlength="254"
                           class="w-full px-5 py-4 bg-slate-50 border-0 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all outline-hidden text-slate-900"
                           placeholder="john@example.com">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700 ml-1">Phone Number</label>
                  <input id="phone" type="tel" v-model="contactForm.phone" maxlength="30"
                         class="w-full px-5 py-4 bg-slate-50 border-0 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all outline-hidden text-slate-900"
                         placeholder="+92 XXX XXXXXXX">
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700 ml-1">How can we help? *</label>
                  <textarea id="message" v-model="contactForm.message" required rows="4" maxlength="2000"
                            class="w-full px-5 py-4 bg-slate-50 border-0 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all outline-hidden text-slate-900 resize-none"
                            placeholder="Describe your dental concern..."></textarea>
                </div>

                <UButton type="submit" block size="xl" :loading="formStatus === 'sending'"
                         class="bg-(--brand) hover:bg-(--brand-dark) text-white h-16 rounded-2xl font-bold shadow-lg mt-4">
                  {{ formStatus === 'success' ? 'Email App Opened' : 'Send Message via Email' }}
                </UButton>

                <p v-if="formStatus === 'success'" class="text-center text-sm text-teal-600 font-medium animate-in fade-in slide-in-from-top-2" aria-live="polite">
                  Thank you! Your email application should be open with your message ready.
                </p>
                <p v-if="formStatus === 'error'" class="text-center text-sm text-red-500 font-medium" aria-live="polite">
                  Please fill in all required fields.
                </p>
                <p class="text-center text-xs text-slate-400 mt-4">
                  Note: This form opens your default email application.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-28 md:pb-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="font-bold text-xl tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed">
              Leading dental clinic in Islamabad offering professional clinical expertise with a focus on patient comfort and esthetics. 16+ years of excellence.
            </p>
          </div>

          <div>
            <h5 class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Quick Links</h5>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-400 hover:text-white transition-colors text-sm font-medium">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Contact Details</h5>
            <ul class="space-y-4 text-sm text-slate-400">
              <li v-if="phoneNumber" class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                <span>{{ phoneNumber }}</span>
              </li>
              <li v-if="fullAddress" class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                <span>{{ fullAddress }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Legal</h5>
            <p class="text-slate-400 text-sm mb-4">© {{ new Date().getFullYear() }} {{ businessName }}. All Rights Reserved.</p>
            <p class="text-[10px] text-slate-600 uppercase tracking-widest leading-loose">
              Clinical Dentistry · Esthetics · Family Care · Islamabad, Pakistan
            </p>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-50 animate-in fade-in slide-in-from-bottom-8 duration-500">
      <div class="bg-slate-900/90 backdrop-blur-xl border border-white/10 rounded-2xl shadow-2xl p-2 flex items-center gap-2 pb-[calc(0.5rem+env(safe-area-inset-bottom))]">
        <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" block size="xl"
                 class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white h-14 rounded-xl font-bold flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone" class="size-5" /> Call Now
        </UButton>
        <UButton v-if="mapsUrl" :to="mapsUrl" target="_blank" size="xl"
                 class="flex-1 bg-white/10 hover:bg-white/20 text-white h-14 rounded-xl font-bold border border-white/10 flex items-center justify-center gap-2">
          <UIcon name="i-lucide-map-pin" class="size-5" /> Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Layout & Typography fixes */
.text-balance {
  text-wrap: balance;
}
.text-pretty {
  text-wrap: pretty;
}

/* Reduced Motion Compliance */
@media (prefers-reduced-motion: reduce) {
  .animate-in {
    animation: none !important;
  }
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}

/* Scroll Padding for Anchors */
html {
  scroll-padding-top: 5rem;
}
</style>
