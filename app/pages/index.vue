<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback data matching the prompt structure
const fallbackData = {
  "longitude": 73.12718699999999,
  "input_id": "18727e5f-a6e1-4c26-a87f-c43b0f5b8866",
  "link": "https://www.google.com/maps/place/The+dentist+by+Dr+Saqba+Hassan+Afridi/data=!4m7!3m6!1s0x38dfedd16b4e6f2d:0x462dc264c0382284!8m2!3d33.565248!4d73.127187!16s%2Fg%2F11lh50qmc1!19sChIJLW9Oa9Ht3zgRhCI4wGTCLUY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "5056911694584357508",
  "title": "The dentist by Dr Saqba Hassan Afridi",
  "categories": [
    "Dental clinic",
    "Esthetics service"
  ],
  "category": "Dental clinic",
  "address": "Police foundation 09, Block D Police Foundation, Islamabad, Pakistan",
  "open_hours": {
    "Friday": ["10 AM–9 PM"],
    "Monday": ["10 AM–9 PM"],
    "Saturday": ["10 AM–9 PM"],
    "Sunday": ["9 AM–8:30 PM"],
    "Thursday": ["10 AM–9 PM"],
    "Tuesday": ["10 AM–9 PM"],
    "Wednesday": ["10 AM–9 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 332 5440403",
  "plus_code": "H48G+3V Islamabad, Pakistan",
  "review_count": 135,
  "review_rating": 4.7,
  "reviews_per_rating": {
    "1": 9,
    "2": 0,
    "3": 2,
    "4": 1,
    "5": 123
  },
  "latitude": 33.565248,
  "longtitude": 73.12718699999999,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLdvm2UFOT-I99NeVLUjuq38x1Jg2F2J_WsDWnx-ttOQgMALfCpK_HpLy2qrfkzTJh-4pf1S7cFdtaql5ytYvqWR4nP_eCK_5kOtJ4dk3KIrcZBapFubGdaNgXe3J7FKs_uRwhcyTg=w408-h306-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x38dfedd16b4e6f2d:0x462dc264c0382284",
  "street_view_url": "",
  "place_id": "ChIJLW9Oa9Ht3zgRhCI4wGTCLUY",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "111650844394444205040",
    "name": "The dentist by Dr Saqba Hassan Afridi (Owner)",
    "link": "https://www.google.com/maps/contrib/111650844394444205040"
  },
  "complete_address": {
    "borough": "Block D Police Foundation",
    "street": "Police foundation 09",
    "city": "Islamabad",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        {
          "name": "Wheelchair accessible entrance",
          "enabled": false
        }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "Abida Fayyaz",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIYcWIAuP5Nd9VTSU9w6b5FSJM4d6mM-Wg0UTwGvJrc8nJaaA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "She is our family dr\nHonest\nDedicated\nProfessional\nIn practise for last 16 years",
      "Images": null,
      "When": "6 days ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tJeFZVZ3hSM1Y0Vm1FNGNXMUVia1ZqTjBadlFYYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/110576708408360289974/reviews?hl=en-US",
      "posted_at_unix_micros": 1796043611354984,
      "updated_at_unix_micros": 1796043611354984,
      "language": "en",
      "translated_lang": "",
      "text_original": "She is our family dr\nHonest\nDedicated\nProfessional\nIn practise for last 16 years",
      "text_translated": "",
      "published_at": "2026-11-30T13:00:11.354984Z"
    },
    {
      "Name": "Bilal Paracha",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVJ0ZNyLMcCuwXIV4GtOo0YtXr9RaEwlLxwR9KhTFh6cklbfD8=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "This is the best dentist in Islamabad. The doctor Sahiba ( Saqba baji) works very well and makes sure there is no pain. If you live anywhere in Islamabad or Rawalpindi, I 100% recommend this dentist.",
      "Images": null,
      "When": "4 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT214blkyZzRXbUppYzNkbGJXd3lla0Z6VHpsb1RYYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/106838328426165558693/reviews?hl=en-US",
      "posted_at_unix_micros": 1784191050851297,
      "updated_at_unix_micros": 1784191050851297,
      "language": "en",
      "translated_lang": "",
      "text_original": "This is the best dentist in Islamabad. The doctor Sahiba ( Saqba baji) works very well and makes sure there is no pain. If you live anywhere in Islamabad or Rawalpindi, I 100% recommend this dentist.",
      "text_translated": "",
      "published_at": "2026-07-16T08:37:30.851297Z"
    },
    {
      "Name": "ANUM IFTIKHAR",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjX6nlFBb3nPf1_ACpwOSk9d7IYIPdhenSZ8XKVptE2_xOAvxD8=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "The doctor was very friendly and listened to us in a very good manner",
      "Images": null,
      "When": "5 days ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tKRWEyNDBkVXg2ZEVwalFWaDNVSEUwTTNOMlltYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/113123907882690790996/reviews?hl=en-US",
      "posted_at_unix_micros": 1796112829316195,
      "updated_at_unix_micros": 1796112829316195,
      "language": "en",
      "translated_lang": "",
      "text_original": "The doctor was very friendly and listened to us in a very good manner",
      "text_translated": "",
      "published_at": "2026-12-01T08:13:49.316195Z"
    },
    {
      "Name": "Nabeel Imdad",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUCcGu7b48eopGh_zQK8LQArAUXnT1PmOWRO7NNjTRxUolhGbCNPA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had an amazing experience here! Doctor is super professional and the environment is really clean!",
      "Images": null,
      "When": "6 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21aMlgyTkdUMjVLVERCUVFYSlNTbGx2T1ZoU01FRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/100951686501907568816/reviews?hl=en-US",
      "posted_at_unix_micros": 1780556233393311,
      "updated_at_unix_micros": 1780556233393311,
      "language": "en",
      "translated_lang": "",
      "text_original": "I had an amazing experience here! Doctor is super professional and the environment is really clean!",
      "text_translated": "",
      "published_at": "2026-06-04T06:57:13.393311Z"
    },
    {
      "Name": "Javeria Akbar",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWFwF9z_n-97CWxAJNknsb8a1u7Lb33QPGrezQBqlRb2DfzmE8=s120-c-rp-mo-br100",
      "Rating": 1,
      "Description": "My sister had the worst experience with them. Not only were they unable to extract the tooth she went in for, but she ended up having to undergo work on two other nearby teeth as well...",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25adU4wVnRhMU5QTW01VmRYWTNaMGxETFVWQ2JXYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 1,
      "author_url": "https://www.google.com/maps/contrib/102590541052398821358/reviews?hl=en-US",
      "posted_at_unix_micros": 1758372934119629,
      "updated_at_unix_micros": 1758372934119629,
      "language": "en",
      "translated_lang": "",
      "text_original": "My sister had the worst experience with them. Not only were they unable to extract the tooth she went in for...",
      "text_translated": "",
      "published_at": "2025-09-20T12:55:34.119629Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => live.value || fallbackData)

const title = computed(() => b.value?.title || 'Dental Clinic')
const category = computed(() => b.value?.category || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Islamabad')
const phone = computed(() => b.value?.phone || '')
const addressStr = computed(() => b.value?.address || '')
const rating = computed(() => b.value?.review_rating || 4.7)
const reviewCount = computed(() => b.value?.review_count || 0)
const thumbnail = computed(() => b.value?.thumbnail || '')

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  },
  title: `${title.value} | ${category.value} in ${city.value}`,
  meta: [
    { name: 'description', content: `Professional dental and esthetics services by ${title.value} in ${city.value}. Trusted patient care with a ${rating.value} rating across ${reviewCount.value} reviews.` },
    { property: 'og:title', content: `${title.value} | ${category.value}` },
    { property: 'og:description', content: `Professional dental and esthetics services in ${city.value}.` },
    { property: 'og:type', content: 'website' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:title', content: `${title.value}` },
    { name: 'twitter:description', content: `Professional dental and esthetics services in ${city.value}.` }
  ]
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineLocalBusiness({
    name: title.value,
    image: thumbnail.value,
    telephone: phone.value,
    address: {
      streetAddress: b.value?.complete_address?.street || addressStr.value,
      addressLocality: city.value,
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude || 33.565248,
      longitude: b.value?.longitude || 73.127187
    },
    priceRange: '$$'
  })
])

// Mobile menu state
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Today's opening hours handling on mounted
const currentDayName = ref('')
const todayHours = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  currentDayName.value = days[d.getDay()]
  if (b.value?.open_hours && b.value.open_hours[currentDayName.value]) {
    todayHours.value = b.value.open_hours[currentDayName.value].join(', ')
  }
})

// Contact Form State & Validation
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

const handleContactSubmit = () => {
  formErrorMsg.value = ''
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Validation
  const trimmedName = form.value.name.trim()
  const trimmedEmail = form.value.email.trim()
  const trimmedMessage = form.value.message.trim()

  if (!trimmedName) {
    formErrorMsg.value = 'Please enter your name.'
    formStatus.value = 'error'
    return
  }
  if (trimmedName.length > 100) {
    formErrorMsg.value = 'Name must be under 100 characters.'
    formStatus.value = 'error'
    return
  }
  if (!trimmedEmail || !trimmedEmail.includes('@') || !trimmedEmail.includes('.')) {
    formErrorMsg.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (!trimmedMessage) {
    formErrorMsg.value = 'Please enter a message.'
    formStatus.value = 'error'
    return
  }
  if (trimmedMessage.length > 2000) {
    formErrorMsg.value = 'Message must be under 2000 characters.'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto
  const recipient = 'dr.saqbahassan@gmail.com' // fallback or general owner contact if available
  const subject = encodeURIComponent(`Enquiry from ${trimmedName} via website`)
  const body = encodeURIComponent(`Name: ${trimmedName}\nEmail: ${trimmedEmail}\nPhone: ${form.value.phone.trim() || 'Not provided'}\n\nMessage:\n${trimmedMessage}`)

  try {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  } catch (e) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Could not open your email application automatically. Please contact us directly.'
  }
}

// FAQ Data
const faqs = [
  {
    q: 'What are your operating hours?',
    a: 'We are open Monday through Saturday from 10 AM to 9 PM, and Sunday from 9 AM to 8:30 PM.'
  },
  {
    q: 'How can I book an appointment?',
    a: 'You can easily book an appointment by calling us directly at ' + phone.value + ' or by filling out the contact form below.'
  },
  {
    q: 'Where is the clinic located?',
    a: 'Our clinic is located at ' + addressStr.value + '.'
  },
  {
    q: 'What services do you provide?',
    a: 'We specialize in professional dental care and esthetics services tailored to your family needs.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-lg sm:text-xl text-neutral-900 tracking-tight flex items-center gap-2">
          <span class="w-8 h-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-sm">
            {{ title.charAt(0) }}
          </span>
          <span class="truncate max-w-[220px] sm:max-w-md">{{ title }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="text-sm font-semibold text-neutral-900 flex items-center gap-2 bg-neutral-50 px-4 py-2.5 rounded-full border border-neutral-200 hover:bg-neutral-100 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-full transition-colors shadow-xs">
            Contact Us
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 text-neutral-700 hover:text-neutral-900 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-neutral-700 font-medium hover:text-(--brand)">About</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-neutral-700 font-medium hover:text-(--brand)">Services</a>
        <a href="#reviews" @click="closeMobileMenu" class="block py-2 text-neutral-700 font-medium hover:text-(--brand)">Reviews</a>
        <a href="#location" @click="closeMobileMenu" class="block py-2 text-neutral-700 font-medium hover:text-(--brand)">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="block py-2 text-neutral-700 font-medium hover:text-(--brand)">FAQ</a>
        <div class="pt-4 flex flex-col gap-2 border-t border-neutral-100">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center justify-center gap-2 w-full py-3 bg-neutral-50 rounded-xl font-medium text-neutral-900 border border-neutral-200">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="flex items-center justify-center w-full py-3 bg-(--brand) text-white rounded-xl font-medium shadow-xs">
            Get in Touch
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-(--brand-soft)/40 to-white py-16 sm:py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-neutral-200 text-xs font-semibold text-neutral-700 shadow-2xs">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" />
                <span>{{ rating }} Rating across {{ reviewCount }} Verified Reviews</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 font-normal text-pretty max-w-2xl mx-auto lg:mx-0">
                Professional dental care and esthetics services in {{ city }}. Dedicated to gentle treatments, expert attention, and lasting patient smiles.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-full bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm text-base">
                  Book an Appointment
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-full bg-white text-neutral-900 border border-neutral-200 font-medium hover:bg-neutral-50 transition-colors text-base">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
                  <span>Call {{ phone }}</span>
                </a>
              </div>

              <div v-if="currentDayName && todayHours" class="pt-4 flex items-center justify-center lg:justify-start gap-2 text-sm text-neutral-500">
                <UIcon name="i-lucide-clock" class="w-4 h-4 text-(--brand)" />
                <span>Today ({{ currentDayName }}): <strong class="text-neutral-700">{{ todayHours }}</strong></span>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-3xl bg-(--brand)/10 blur-xl"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-xl border border-neutral-200 bg-white aspect-4/3">
                  <img 
                    v-if="thumbnail" 
                    :src="thumbnail" 
                    :alt="title" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full bg-(--brand-soft) flex items-center justify-center text-(--brand) font-semibold p-8 text-center">
                    {{ title }}
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-200 bg-neutral-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-neutral-900">{{ rating }} / 5.0</p>
              <p class="text-xs sm:text-sm text-neutral-500 font-medium">Patient Rating</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-neutral-900">{{ reviewCount }}+</p>
              <p class="text-xs sm:text-sm text-neutral-500 font-medium">Verified Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-neutral-900">16+ Years</p>
              <p class="text-xs sm:text-sm text-neutral-500 font-medium">Professional Practice</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-neutral-900">Islamabad</p>
              <p class="text-xs sm:text-sm text-neutral-500 font-medium">Convenient Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-semibold uppercase tracking-wider">
                About The Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Dedicated dental and esthetics care focused on comfort and integrity
              </h2>
              <p class="text-neutral-600 text-base sm:text-lg leading-relaxed">
                Led with over 16 years of hands-on practice experience, {{ title }} provides comprehensive dental treatments and esthetics services in {{ city }}. We prioritize patient comfort, honest consultations, and meticulous clinical standards.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="mt-1 w-5 h-5 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="w-3.5 h-3.5" />
                  </div>
                  <p class="text-neutral-700 font-medium">Honest recommendations and transparent treatment plans.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 w-5 h-5 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="w-3.5 h-3.5" />
                  </div>
                  <p class="text-neutral-700 font-medium">Gentle techniques designed to minimize discomfort.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 w-5 h-5 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="w-3.5 h-3.5" />
                  </div>
                  <p class="text-neutral-700 font-medium">Clean, professional environment adhering to rigorous hygiene standards.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 bg-neutral-50 p-8 sm:p-12 rounded-3xl border border-neutral-200 relative">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Patient Feedback Summary</h3>
                <p class="text-neutral-600 italic">
                  "This is the best dentist in Islamabad. The doctor works very well and makes sure there is no pain..."
                </p>
                <div class="flex items-center gap-4 pt-4 border-t border-neutral-200">
                  <div class="w-12 h-12 rounded-full bg-(--brand) text-white font-bold flex items-center justify-center text-lg">
                    BP
                  </div>
                  <div>
                    <p class="font-semibold text-neutral-900">Bilal Paracha</p>
                    <p class="text-xs text-neutral-500">Verified Patient Review</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 sm:py-28 bg-neutral-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-semibold uppercase tracking-wider">
              Our Offerings
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Professional Categories & Services
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Specialized clinical care tailored to your oral health and esthetic needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            
            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4 hover:border-(--brand) transition-colors">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Clinic</h3>
              <p class="text-neutral-600 leading-relaxed">
                Comprehensive dental examinations, professional cleanings, preventive care, restorative procedures, and expert tooth extractions performed with utmost care.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4 hover:border-(--brand) transition-colors">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Esthetics Service</h3>
              <p class="text-neutral-600 leading-relaxed">
                Specialized dental esthetic treatments designed to enhance your smile, improve facial harmony, and boost confidence with safe, modern techniques.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-semibold uppercase tracking-wider">
              Why Patients Choose Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Committed to Exceptional Patient Care
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-200 space-y-4">
              <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="text-lg font-bold text-neutral-900">Friendly & Attentive</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Reviewers frequently highlight the friendly demeanor and attentive listening manner of Dr. Saqba Hassan Afridi during consultations.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-200 space-y-4">
              <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="text-lg font-bold text-neutral-900">Pain-Conscious Approach</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Patients note dedicated efforts made to ensure procedures are performed smoothly while prioritizing patient comfort and pain minimization.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-200 space-y-4">
              <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="text-lg font-bold text-neutral-900">Immaculate Environment</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Our clinic maintains a pristine, highly sanitized environment to guarantee patient safety and professional peace of mind.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Customer Reviews -->
      <section id="reviews" class="py-20 sm:py-28 bg-neutral-50/50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4 max-w-xl">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-semibold uppercase tracking-wider">
                Patient Feedback
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Selected Reviews
              </h2>
              <p class="text-neutral-600 text-base">
                Read authentic experiences shared by verified patients visiting our clinic in Islamabad.
              </p>
            </div>
            <div class="flex items-center gap-3 bg-white px-6 py-4 rounded-2xl border border-neutral-200 shadow-xs">
              <div class="text-3xl font-bold text-neutral-900">{{ rating }}</div>
              <div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                </div>
                <p class="text-xs text-neutral-500 mt-0.5">Based on {{ reviewCount }} Google reviews</p>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(review, index) in (b?.user_reviews || [])" 
              :key="review.review_id || index"
              class="bg-white p-6 rounded-2xl border border-neutral-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="s in (review.Rating || 5)" :key="s" name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-500" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ review.When }}</span>
                </div>
                
                <p class="text-neutral-700 text-sm leading-relaxed italic line-clamp-6">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-100">
                <img 
                  v-if="review.ProfilePicture" 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  class="w-10 h-10 rounded-full object-cover"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center text-sm">
                  {{ review.Name?.charAt(0) || 'P' }}
                </div>
                <div>
                  <p class="font-semibold text-sm text-neutral-900">{{ review.Name }}</p>
                  <p class="text-xs text-neutral-500">Verified Google Review</p>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="location" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">
            
            <!-- Opening Hours -->
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-semibold uppercase tracking-wider">
                Schedule
              </span>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900">
                Opening Hours
              </h2>
              <p class="text-neutral-600 text-sm">
                We are open 7 days a week to accommodate your dental needs in Islamabad.
              </p>

              <div class="bg-neutral-50 rounded-2xl border border-neutral-200 divide-y divide-neutral-200 overflow-hidden text-sm">
                <div 
                  v-for="(times, day) in (b?.open_hours || {})" 
                  :key="day"
                  class="px-6 py-3.5 flex items-center justify-between"
                  :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-dark)': day === currentDayName }"
                >
                  <span class="text-neutral-700">{{ day }}</span>
                  <span class="text-neutral-900">{{ Array.isArray(times) ? times.join(', ') : times }}</span>
                </div>
              </div>

              <div v-if="phone" class="pt-2">
                <a :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:underline">
                  <UIcon name="i-lucide-phone" class="w-4 h-4" />
                  <span>Call us for appointment scheduling: {{ phone }}</span>
                </a>
              </div>
            </div>

            <!-- Location & Map -->
            <div class="lg:col-span-7 space-y-6">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-semibold uppercase tracking-wider">
                Find Us
              </span>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900">
                Clinic Location
              </h2>
              <p class="text-neutral-600 text-sm">
                {{ addressStr }}
              </p>

              <div class="rounded-2xl overflow-hidden border border-neutral-200 bg-neutral-100 h-80 relative">
                <iframe 
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-neutral-500">
                  Map location available upon request.
                </div>
              </div>

              <div class="flex items-center gap-4">
                <a 
                  v-if="b?.latitude && b?.longitude"
                  :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-(--brand) text-white text-sm font-medium hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  <span>Get Directions</span>
                </a>
                <a 
                  v-if="b?.link"
                  :href="b.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-white text-neutral-900 border border-neutral-200 text-sm font-medium hover:bg-neutral-50 transition-colors"
                >
                  <span>View on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="w-3.5 h-3.5" />
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 sm:py-28 bg-neutral-50/50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-semibold uppercase tracking-wider">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base">
              Common questions about our practice, hours, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqs" 
              :key="idx"
              class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-2xs open:border-(--brand) transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-base sm:text-lg">
                <span>{{ faq.q }}</span>
                <span class="ml-4 w-6 h-6 rounded-full bg-neutral-100 flex items-center justify-center text-neutral-500 group-open:rotate-180 group-open:bg-(--brand-soft) group-open:text-(--brand) transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="w-4 h-4" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm sm:text-base leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-semibold uppercase tracking-wider">
                  Get in Touch
                </span>
                <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                  Contact Us
                </h2>
                <p class="text-neutral-600 text-base">
                  Have questions or ready to book your visit? Reach out to us through phone or send an inquiry using our contact form.
                </p>
              </div>

              <div class="space-y-6">
                <div v-if="phone" class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-neutral-400 uppercase font-semibold tracking-wider">Phone</p>
                    <a :href="`tel:${phone}`" class="text-lg font-bold text-neutral-900 hover:text-(--brand) transition-colors">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-neutral-400 uppercase font-semibold tracking-wider">Address</p>
                    <p class="text-neutral-900 font-medium">{{ addressStr }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-neutral-400 uppercase font-semibold tracking-wider">Hours</p>
                    <p class="text-neutral-900 font-medium">Mon-Sat: 10 AM–9 PM | Sun: 9 AM–8:30 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200">
              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                <div class="space-y-2">
                  <h3 class="text-2xl font-bold text-neutral-900">Send an Enquiry</h3>
                  <p class="text-sm text-neutral-600">Fill out the form below to prepare an email message directly to our clinic.</p>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium border border-red-200" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium border border-teal-200" aria-live="polite">
                  Your email app should have opened with your message ready. If it did not, please contact us directly at <a href="tel:+923325440403" class="underline font-bold">{{ phone }}</a>.
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Sarah Ahmed"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="contact-email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. sarah@example.com"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-neutral-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="contact-phone" 
                    v-model="form.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="e.g. +92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-neutral-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message" 
                    v-model="form.message" 
                    required 
                    rows="4"
                    maxlength="2000"
                    placeholder="How can we help you with your dental needs?"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  ></textarea>
                </div>

                <div class="space-y-4 pt-2">
                  <button 
                    type="submit" 
                    class="w-full py-4 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm text-base flex items-center justify-center gap-2"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="w-4 h-4" />
                  </button>
                  <p class="text-xs text-neutral-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4">
            <div class="font-bold text-lg text-white tracking-tight flex items-center gap-2">
              <span class="w-8 h-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold text-sm">
                {{ title.charAt(0) }}
              </span>
              <span class="truncate">{{ title }}</span>
            </div>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Professional dental and esthetics care in {{ city }}, dedicated to gentle treatments and lasting smiles.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm">Quick Links</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Hours</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm">Contact Information</h4>
            <ul class="space-y-2.5 text-sm">
              <li v-if="phone">Phone: <a :href="`tel:${phone}`" class="text-white hover:underline">{{ phone }}</a></li>
              <li>Address: {{ addressStr }}</li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm">Opening Hours</h4>
            <p class="text-sm text-neutral-400">
              Monday – Saturday: 10 AM – 9 PM<br />
              Sunday: 9 AM – 8:30 PM
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Professional services in {{ city }}.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a 
        v-if="phone" 
        :href="`tel:${phone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-full bg-neutral-100 text-neutral-900 font-semibold text-sm border border-neutral-200"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-full bg-(--brand) text-white font-semibold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        <span>Contact Us</span>
      </a>
    </div>

  </div>
</template>
</script>
