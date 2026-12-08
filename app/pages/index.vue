<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback data matching the JSON structure if fetch fails
const fallbackData = {
  "longitude": 67.0395832,
  "title": "M&C Dental Co",
  "categories": ["Dental clinic"],
  "category": "Dental clinic",
  "address": "R24Q+HRG M&C Dental Co, DHA Phase 5 Tauheed Commercial Area Defence V Defence Housing Authority, Karachi, 75500, Pakistan",
  "open_hours": {
    "Friday": ["Closed"],
    "Monday": ["11 AM–8 PM"],
    "Saturday": ["11 AM–8 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["11 AM–8 PM"],
    "Tuesday": ["11 AM–8 PM"],
    "Wednesday": ["11 AM–8 PM"]
  },
  "web_site": "",
  "phone": "+92 21 35294835",
  "review_count": 1,
  "review_rating": 5,
  "reviews_per_rating": { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  "latitude": 24.8064331,
  "longtitude": 67.0395832,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLfyYwn1qrVAUSPLuLitMRDXykohyxzqjSC6VJNIfdDZRnUBPGQWohJO3wwE6dzUtqRKF3rgVW3oXm1ktpG0g3PWgku7r5V5e8yVRzosVtBaOOkOAJ8aLJQH3NQl0W_twMjNmRiQJQ=w408-h613-k-no",
  "timezone": "Asia/Karachi",
  "complete_address": {
    "borough": "DHA Phase 5 Tauheed Commercial Area Defence V Defence Housing Authority",
    "street": "R24Q+HRG",
    "city": "Karachi",
    "postal_code": "75500",
    "state": "",
    "country": "PK"
  },
  "user_reviews": [
    {
      "Name": "Tabish Mukhtar Hussain",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKjQcA4ZGJq7ncTiXA0nsDoy0kqHclW0D4s6ojfjMNTd4opIA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Best dental practice",
      "When": "10 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURnNGFuSklREAE",
      "source": "Google",
      "language": "en",
      "text_original": "Best dental practice",
      "published_at": "2016-09-21T09:55:22.792Z"
    }
  ]
}

const b = computed(() => rawData.value || fallbackData)

const cleanString = (value: unknown): string => {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

const safeArray = <T = unknown>(value: unknown): T[] => {
  return Array.isArray(value) ? value as T[] : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'M&C Dental Co')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const businessAddressFull = computed(() => cleanString(b.value?.address))
const businessThumbnail = computed(() => cleanString(b.value?.thumbnail))

const ratingValue = computed(() => Number(b.value?.review_rating) || 5)
const reviewCountValue = computed(() => Number(b.value?.review_count) || 1)

// SEO & Metadata
useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Visit ${businessTitle.value}, a professional ${businessCategory.value.toLowerCase()} located in ${businessCity.value}. View opening hours, reviews, and contact information.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Professional ${businessCategory.value.toLowerCase()} in ${businessCity.value}. Professional dental care and patient comfort.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${businessCategory.value}`,
  twitterDescription: `Professional ${businessCategory.value.toLowerCase()} in ${businessCity.value}.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: businessTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    image: businessThumbnail.value || undefined,
    telephone: businessPhone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || undefined,
      addressLocality: businessCity.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value?.latitude) || 24.8064331,
      longitude: Number(b.value?.longitude) || 67.0395832
    },
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[0] : undefined,
      closes: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[1] : undefined
    })).filter(h => h.opens)
  })
])

// Mobile menu state
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Current day highlighting
const currentDay = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})

// Contact Form State & Logic
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // Honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

const handleContactSubmit = () => {
  if (formWebsite.value) {
    // Honeypot triggered, silently succeed
    formStatus.value = 'success'
    formFeedback.value = 'Your message has been prepared.'
    return
  }

  const name = cleanString(formName.value)
  const email = cleanString(formEmail.value)
  const message = cleanString(formMessage.value)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formFeedback.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@mc-dental.example' // fallback or general recipient if email missing
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened with your message ready to send.'
  } catch {
    formStatus.value = 'error'
    formFeedback.value = 'Could not open email application. Please contact us directly by phone or email.'
  }
}

const faqs = [
  {
    question: 'What are your operating hours?',
    answer: 'We are open Monday through Saturday from 11:00 AM to 8:00 PM. We are closed on Sundays and Fridays.'
  },
  {
    question: 'Where is the clinic located?',
    answer: `We are conveniently located at ${businessAddressFull.value || 'DHA Phase 5 Tauheed Commercial Area, Karachi'}.`
  },
  {
    question: 'How can I schedule an appointment?',
    answer: `You can easily reach us by phone at ${businessPhone.value || 'our listed contact number'} or by filling out the contact form on this page.`
  },
  {
    question: 'What dental services do you provide?',
    answer: `As a professional ${businessCategory.value.toLowerCase()}, we provide comprehensive dental care tailored to your oral health needs.`
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip to content link for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-800">
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-xl tracking-tight text-zinc-900 flex items-center gap-2">
          <UIcon name="i-lucide-activity" class="size-6 text-(--brand)" />
          <span>{{ businessTitle }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <template v-if="businessPhone">
            <UButton :to="`tel:${businessPhone}`" color="neutral" variant="subtle" icon="i-lucide-phone" size="md">
              {{ businessPhone }}
            </UButton>
          </template>
          <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2 rounded-lg transition-colors">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-zinc-700 font-medium" @click="closeMobileMenu">About</a>
        <a href="#services" class="block py-2 text-zinc-700 font-medium" @click="closeMobileMenu">Services</a>
        <a href="#reviews" class="block py-2 text-zinc-700 font-medium" @click="closeMobileMenu">Reviews</a>
        <a href="#hours" class="block py-2 text-zinc-700 font-medium" @click="closeMobileMenu">Hours</a>
        <a href="#contact" class="block py-2 text-zinc-700 font-medium" @click="closeMobileMenu">Contact</a>
        <div class="pt-4 flex flex-col gap-2">
          <template v-if="businessPhone">
            <UButton :to="`tel:${businessPhone}`" block variant="subtle" icon="i-lucide-phone">
              {{ businessPhone }}
            </UButton>
          </template>
          <UButton to="#contact" block class="bg-(--brand) text-white" @click="closeMobileMenu">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-24 lg:pb-32 overflow-hidden bg-gradient-to-b from-cyan-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-100/80 text-cyan-900 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="size-4 text-(--brand)" />
                <span>Professional {{ businessCategory }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl text-pretty">
                Dedicated dental care and professional oral health services located in {{ businessCity }}. Experience comfortable, reliable treatments tailored to your smile.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6 py-3 rounded-xl font-medium shadow-sm transition-all">
                  Get in Touch
                </UButton>
                <template v-if="businessPhone">
                  <UButton :to="`tel:${businessPhone}`" size="xl" variant="outline" color="neutral" icon="i-lucide-phone" class="px-6 py-3 rounded-xl">
                    Call Practice
                  </UButton>
                </template>
              </div>

              <div v-if="reviewCountValue > 0" class="pt-6 flex items-center gap-4 border-t border-zinc-200/60">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <div class="text-sm font-medium text-zinc-700">
                  <span class="font-bold text-zinc-900">{{ ratingValue }}.0</span> rating based on <span class="font-bold text-zinc-900">{{ reviewCountValue }}</span> patient review
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 lg:aspect-square rounded-3xl overflow-hidden shadow-2xl bg-zinc-100 border border-zinc-200/80">
                  <img
                    v-if="businessThumbnail"
                    :src="businessThumbnail"
                    :alt="businessTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  >
                  <div v-else class="w-full h-full flex flex-col items-center justify-center text-zinc-400 p-8 text-center bg-cyan-50/50">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand) mb-4 opacity-80" />
                    <span class="text-lg font-medium text-zinc-700">{{ businessTitle }}</span>
                    <span class="text-sm text-zinc-500">{{ businessCategory }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick Facts Bar -->
      <section class="border-y border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center gap-3 justify-center md:justify-start">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <div>
                <p class="text-xs text-zinc-500 font-medium">Location</p>
                <p class="text-sm font-semibold text-zinc-900 truncate max-w-[200px]">{{ businessCity }}</p>
              </div>
            </div>

            <div class="flex items-center gap-3 justify-center md:justify-start">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div>
                <p class="text-xs text-zinc-500 font-medium">Schedule</p>
                <p class="text-sm font-semibold text-zinc-900">Mon - Sat (11 AM - 8 PM)</p>
              </div>
            </div>

            <div class="flex items-center gap-3 justify-center md:justify-start">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-phone-call" class="size-5" />
              </div>
              <div>
                <p class="text-xs text-zinc-500 font-medium">Phone Support</p>
                <p class="text-sm font-semibold text-zinc-900">{{ businessPhone || 'Available' }}</p>
              </div>
            </div>

            <div class="flex items-center gap-3 justify-center md:justify-start">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <div>
                <p class="text-xs text-zinc-500 font-medium">Patient Satisfaction</p>
                <p class="text-sm font-semibold text-zinc-900">5-Star Rated Practice</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-zinc-100 text-zinc-800 text-xs font-semibold uppercase tracking-wider">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Professional dental care focused on your health and comfort
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                {{ businessTitle }} is a dedicated {{ businessCategory.toLowerCase() }} committed to providing thorough, professional oral healthcare services. Located in the heart of {{ businessCity }}, our practice emphasizes patient wellbeing, clear communication, and reliable treatments in a welcoming environment.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3 p-4 rounded-xl border border-zinc-100 bg-zinc-50/50">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Experienced Care</h3>
                    <p class="text-xs text-zinc-500 mt-1">Professional dental treatments tailored to your needs.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-4 rounded-xl border border-zinc-100 bg-zinc-50/50">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Patient-Centric</h3>
                    <p class="text-xs text-zinc-500 mt-1">Comfortable clinic environment with flexible operating hours.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gradient-to-br from-cyan-900 to-zinc-900 rounded-3xl p-8 sm:p-12 text-white shadow-xl relative overflow-hidden">
                <div class="absolute -right-12 -bottom-12 opacity-10">
                  <UIcon name="i-lucide-stethoscope" class="size-64" />
                </div>
                <h3 class="text-2xl font-bold tracking-tight mb-4">Visit Our Clinic</h3>
                <p class="text-cyan-100 text-sm leading-relaxed mb-6">
                  {{ businessAddressFull || 'Conveniently situated in DHA Phase 5, Karachi.' }}
                </p>
                <div class="space-y-4 pt-2 border-t border-cyan-800/60">
                  <div class="flex items-center gap-3 text-sm">
                    <UIcon name="i-lucide-phone" class="size-4 text-cyan-400 shrink-0" />
                    <span>{{ businessPhone || 'Contact via inquiry form' }}</span>
                  </div>
                  <div class="flex items-center gap-3 text-sm">
                    <UIcon name="i-lucide-calendar" class="size-4 text-cyan-400 shrink-0" />
                    <span>Open Monday – Saturday, 11:00 AM – 8:00 PM</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Our Dental Services</h2>
            <p class="text-zinc-600">Comprehensive dental care and professional oral health treatments designed to keep your smile healthy.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/70 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Dentistry</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Routine check-ups, cleanings, and preventive care to maintain optimal oral hygiene and dental health.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/70 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Restorative Care</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Professional restorative treatments to repair damaged teeth, restore functionality, and enhance dental wellness.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/70 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Patient Consultation</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Personalized consultations and professional assessments for targeted dental treatments and care planning.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">Ready to prioritize your dental health?</h2>
          <p class="text-cyan-100 max-w-xl mx-auto text-sm sm:text-base">
            Contact {{ businessTitle }} today to book your appointment or inquire about our professional dental services.
          </p>
          <div class="pt-2">
            <UButton to="#contact" size="xl" class="bg-white text-(--brand) hover:bg-cyan-50 font-semibold px-8 py-3 rounded-xl shadow-md transition-all">
              Book Your Appointment
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Patient Reviews</h2>
            <p class="text-zinc-600">Read what our patients have to say about their experience at {{ businessTitle }}.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-1 gap-8 max-w-2xl mx-auto">
            <template v-for="review in safeArray(b?.user_reviews)" :key="review.review_id">
              <div class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="review.ProfilePicture"
                      :src="review.ProfilePicture"
                      :alt="review.Name || 'Patient'"
                      class="size-12 rounded-full object-cover border border-zinc-200"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    >
                    <div v-else class="size-12 rounded-full bg-cyan-100 text-cyan-800 font-bold flex items-center justify-center">
                      {{ (review.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-zinc-900">{{ review.Name || 'Verified Patient' }}</h3>
                      <p class="text-xs text-zinc-500">{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : (review.When || 'Recent review') }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (Number(review.Rating) || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                </div>
                <p class="text-zinc-700 italic text-base leading-relaxed">
                  "{{ review.text_original || review.Description }}"
                </p>
                <div class="text-xs font-semibold text-zinc-400 uppercase tracking-wider">
                  Source: Google Reviews
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Opening Hours</h2>
            <p class="text-zinc-600">Plan your visit to {{ businessTitle }}.</p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200/80 shadow-xs overflow-hidden">
            <div class="divide-y divide-zinc-100">
              <template v-for="(hours, day) in (b?.open_hours || {})" :key="day">
                <div
                  class="flex items-center justify-between px-6 py-4 text-sm"
                  :class="{ 'bg-cyan-50/60 font-semibold text-(--brand)': day === currentDay }"
                >
                  <span class="text-zinc-900 flex items-center gap-2">
                    {{ day }}
                    <span v-if="day === currentDay" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
                  </span>
                  <span :class="hours[0] === 'Closed' ? 'text-rose-600 font-medium' : 'text-zinc-600 font-medium'">
                    {{ Array.isArray(hours) ? hours.join(', ') : 'Closed' }}
                  </span>
                </div>
              </template>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Our Location</h2>
            <p class="text-zinc-600">{{ businessAddressFull || 'Visit our dental clinic in Karachi.' }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-zinc-50 p-8 rounded-2xl border border-zinc-200/80">
              <div class="flex items-start gap-4">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <div>
                  <h3 class="font-bold text-zinc-900 text-base">Address</h3>
                  <p class="text-sm text-zinc-600 mt-1 leading-relaxed">{{ businessAddressFull }}</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="size-5" />
                </div>
                <div>
                  <h3 class="font-bold text-zinc-900 text-base">Phone Number</h3>
                  <p class="text-sm text-zinc-600 mt-1">{{ businessPhone || 'Not available' }}</p>
                </div>
              </div>

              <div class="pt-4">
                <UButton
                  v-if="b?.latitude && b?.longitude"
                  :to="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  block
                  class="bg-(--brand) text-white font-medium py-3 rounded-xl"
                  icon="i-lucide-external-link"
                >
                  Open in Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] rounded-2xl overflow-hidden border border-zinc-200 shadow-sm">
              <iframe
                v-if="b?.latitude && b?.longitude"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              />
              <div v-else class="w-full h-full flex items-center justify-center bg-zinc-100 text-zinc-500">
                Map coordinates not available
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Frequently Asked Questions</h2>
            <p class="text-zinc-600">Find answers to common questions about our practice and services.</p>
          </div>

          <div class="space-y-4">
            <template v-for="(faq, index) in faqs" :key="index">
              <details class="group bg-white rounded-2xl border border-zinc-200/80 p-6 shadow-xs open:ring-1 open:ring-cyan-500 transition-all">
                <summary class="font-bold text-zinc-900 cursor-pointer list-none flex items-center justify-between">
                  <span>{{ faq.question }}</span>
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
                </summary>
                <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                  {{ faq.answer }}
                </p>
              </details>
            </template>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Contact Us</h2>
            <p class="text-zinc-600">Send an inquiry or reach out to {{ businessTitle }} directly.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Details -->
            <div class="lg:col-span-5 space-y-8 bg-zinc-50 p-8 rounded-3xl border border-zinc-200/80">
              <h3 class="text-xl font-bold text-zinc-900">Get in touch</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                We are ready to answer your questions and assist with your dental care needs. Contact us via phone or fill out the form.
              </p>

              <div class="space-y-6 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Phone</p>
                    <a :href="`tel:${businessPhone}`" class="text-sm font-semibold text-zinc-900 hover:text-(--brand)">
                      {{ businessPhone || 'Not provided' }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Location</p>
                    <p class="text-sm font-semibold text-zinc-900">{{ businessAddressFull }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Hours</p>
                    <p class="text-sm font-semibold text-zinc-900">Mon - Sat: 11:00 AM – 8:00 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-sm">
              <form class="space-y-6" @submit.prevent="handleContactSubmit">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="formWebsite" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-rose-500">*</span></label>
                    <input
                      id="name"
                      v-model="formName"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm"
                    >
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-rose-500">*</span></label>
                    <input
                      id="email"
                      v-model="formEmail"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                  <input
                    id="phone"
                    v-model="formPhone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 21 ..."
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm"
                  >
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-rose-500">*</span></label>
                  <textarea
                    id="message"
                    v-model="formMessage"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="How can we help you with your dental care?"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm"
                  />
                </div>

                <div>
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3.5 px-6 rounded-xl transition-colors shadow-sm disabled:opacity-50"
                  >
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                  </button>
                  <p class="text-xs text-zinc-500 mt-2 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formFeedback" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-rose-50 text-rose-700 border border-rose-200' : 'bg-cyan-50 text-cyan-900 border border-cyan-200'">
                  {{ formFeedback }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <h3 class="text-white font-bold text-lg flex items-center gap-2">
              <UIcon name="i-lucide-activity" class="size-5 text-(--brand)" />
              <span>{{ businessTitle }}</span>
            </h3>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional {{ businessCategory.toLowerCase() }} located in {{ businessCity }}. Providing dedicated dental care and patient support.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm">Contact Info</h4>
            <div class="space-y-2 text-sm">
              <p>{{ businessAddressFull }}</p>
              <p v-if="businessPhone">{{ businessPhone }}</p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 text-xs text-zinc-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Professional {{ businessCategory }} in {{ businessCity }}.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <template v-if="businessPhone">
        <UButton :to="`tel:${businessPhone}`" block variant="outline" color="neutral" icon="i-lucide-phone" class="flex-1 py-3">
          Call
        </UButton>
      </template>
      <UButton to="#contact" block class="flex-1 bg-(--brand) text-white py-3">
        Book
      </UButton>
    </div>
  </div>
</template>
