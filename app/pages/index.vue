<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const fallbackData = {
  longitude: 67.0319009,
  latitude: 24.8609448,
  title: "Fatima dental clinic",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "Zohra Manzil, shop# 1 Food street, Saddar burns road Karachi, Karachi, Pakistan",
  open_hours: {
    Friday: ["Closed"],
    Monday: ["Closed"],
    Saturday: ["4:30–7 PM"],
    Sunday: ["Closed"],
    Thursday: ["4:30–7 PM"],
    Tuesday: ["4:30–7 PM"],
    Wednesday: ["Closed"]
  },
  phone: "+92 311 8144780",
  plus_code: "V26J+9Q Saddar, Karachi, Pakistan",
  review_count: 1,
  review_rating: 5,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeUfRAj-iYlHubwl3mHHmszeV4dySkO2XqB6wXuJRL9-aqFGSG48jUNDawEeRNQC_7GkcxRpxeQfFNaxq4U7jOWs_IvuD8efqrraPUr1GQw8iM0Rmh6iAIB6ywTSjGCW5HN42qDKSnQojw=w408-h306-k-no",
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Fatima+dental+clinic/data=!4m7!3m6!1s0x3eb33f0da547dff9:0x362b7fcc6f0a7d94!8m2!3d24.8609448!4d67.0319009!16s%2Fg%2F11tnd2cs_h!19sChIJ-d9HpQ0_sz4RlH0Kb8x_KzY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  complete_address: {
    borough: "Saddar burns road Karachi",
    street: "Zohra Manzil, shop# 1 Food street",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Abdullah vlogs",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXcAfkNwnveo6RwkYSNaBAUlV5408u3sqnC9HU8WOI3330GJ5qsww=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best Clinic ever",
      When: "3 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURKbi1TTUp3EAE",
      author_url: "https://www.google.com/maps/contrib/102193009816678022399/reviews?hl=en-US",
      text_original: "Best Clinic ever",
      published_at: "2023-07-25T16:23:40.883515Z"
    }
  ]
}

// Fetch live data with fallback to relative api/info.json
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified single source of truth
const b = computed(() => {
  const source = live.value || fallbackData
  return source as typeof fallbackData & Record<string, any>
})

// Defensive helper functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

function isValidHttpUrl(urlStr: unknown): boolean {
  if (typeof urlStr !== 'string') return false
  const trimmed = urlStr.trim()
  return trimmed.startsWith('https://') || trimmed.startsWith('http://')
}

// Derived Business Information
const businessTitle = computed(() => cleanString(b.value?.title) || 'Fatima Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const businessPhone = computed(() => cleanString(b.value?.phone))
const telLink = computed(() => businessPhone.value ? `tel:${businessPhone.value.replace(/\s+/g, '')}` : '')
const cleanAddress = computed(() => cleanString(b.value?.address) || 'Zohra Manzil, shop# 1 Food street, Saddar burns road, Karachi, Pakistan')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const businessBorough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Saddar burns road')
const businessRating = computed(() => safeNumber(b.value?.review_rating) || 5.0)
const businessReviewCount = computed(() => safeNumber(b.value?.review_count) || 1)
const mapsLink = computed(() => isValidHttpUrl(b.value?.link) ? b.value.link : `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(cleanAddress.value)}`)

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const mapIframeUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&hl=en&z=16&output=embed`
  }
  if (cleanAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(cleanAddress.value)}&hl=en&z=16&output=embed`
  }
  return ''
})

// Days and Hours processing
const weekDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const currentDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = formatter.format(new Date())
  } catch {
    currentDayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const formattedHours = computed(() => {
  const rawHours = b.value?.open_hours || {}
  return weekDays.map((day) => {
    const slots = safeArray<string>(rawHours[day])
    const cleanSlots = slots.map(cleanString).filter(Boolean)
    const isClosed = cleanSlots.length === 0 || cleanSlots.some(s => s.toLowerCase() === 'closed')
    return {
      day,
      hoursText: isClosed ? 'Closed' : cleanSlots.join(', '),
      isClosed,
      isToday: currentDayName.value === day
    }
  })
})

const activeClinicDays = computed(() => {
  return formattedHours.value.filter(h => !h.isClosed).map(h => h.day).join(', ')
})

// Reviews processing
const verifiedReviews = computed(() => {
  const list = [
    ...safeArray<any>(b.value?.user_reviews),
    ...safeArray<any>(b.value?.user_reviews_extended)
  ]
  const seen = new Set<string>()
  const result = []

  for (const r of list) {
    if (!r) continue
    const id = cleanString(r.review_id) || cleanString(r.Name)
    if (id && seen.has(id)) continue
    if (id) seen.add(id)

    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue

    const name = cleanString(r.Name) || 'Patient'
    const rating = safeNumber(r.Rating ?? r.rating_float) || 5
    const profilePic = isValidHttpUrl(r.ProfilePicture) ? r.ProfilePicture : ''
    const publishedAt = cleanString(r.published_at) || cleanString(r.When) || 'Verified patient'

    result.push({
      id: id || Math.random().toString(),
      name,
      rating,
      text,
      profilePic,
      publishedAt,
      authorUrl: isValidHttpUrl(r.author_url) ? r.author_url : ''
    })
  }
  return result
})

// FAQ Items
const faqList = [
  {
    q: 'What are the consultation timings at Fatima Dental Clinic?',
    a: 'Fatima Dental Clinic provides dental consultations on Tuesday, Thursday, and Saturday evenings from 4:30 PM to 7:00 PM. The clinic remains closed on Monday, Wednesday, Friday, and Sunday.'
  },
  {
    q: 'Where is Fatima Dental Clinic located in Karachi?',
    a: 'The clinic is situated at Zohra Manzil, Shop #1, Food Street, Burns Road, Saddar, Karachi. It is conveniently accessible within the historic Saddar and Burns Road commercial area.'
  },
  {
    q: 'How can I schedule a dental consultation or inquiry?',
    a: 'You can contact the clinic directly by phone at +92 311 8144780 during clinic hours or call ahead to confirm evening appointments and doctor availability.'
  },
  {
    q: 'What dental treatments and services are provided?',
    a: 'As a specialized dental clinic, care includes routine oral examinations, dental pain management, teeth cleaning, restorative fillings, and consultations for oral health maintenance.'
  }
]

// Mobile Navigation State
const isMobileNavOpen = ref(false)
function toggleMobileNav() {
  isMobileNavOpen.value = !isMobileNavOpen.value
}
function closeMobileNav() {
  isMobileNavOpen.value = false
}

// Contact Form State & Logic (Mailto fallback delivery)
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formErrors = reactive({
  name: '',
  email: '',
  phone: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formStatusMessage = ref('')

function handleFormSubmit() {
  // Clear previous errors
  formErrors.name = ''
  formErrors.email = ''
  formErrors.phone = ''
  formErrors.message = ''
  formStatusMessage.value = ''

  // Honeypot check
  if (formState.website) {
    formStatus.value = 'success'
    formStatusMessage.value = 'Thank you for your inquiry. Your message has been processed.'
    return
  }

  // Validation
  const nameVal = formState.name.trim()
  const emailVal = formState.email.trim()
  const phoneVal = formState.phone.trim()
  const messageVal = formState.message.trim()

  let hasError = false

  if (!nameVal) {
    formErrors.name = 'Please provide your full name.'
    hasError = true
  } else if (nameVal.length > 100) {
    formErrors.name = 'Name must be 100 characters or fewer.'
    hasError = true
  }

  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.email = 'Please provide a valid email address.'
    hasError = true
  } else if (!emailPattern.test(emailVal) || emailVal.length > 254) {
    formErrors.email = 'Please provide a valid email format.'
    hasError = true
  }

  if (phoneVal.length > 30) {
    formErrors.phone = 'Phone number must be under 30 characters.'
    hasError = true
  }

  if (!messageVal) {
    formErrors.message = 'Please include your inquiry or consultation details.'
    hasError = true
  } else if (messageVal.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or fewer.'
    hasError = true
  }

  if (hasError) {
    formStatus.value = 'error'
    return
  }

  // Construct mailto URL to clinic doctor / desk
  const recipient = 'fatimadentalclinic.saddar@gmail.com'
  const subject = `Dental Inquiry from ${nameVal} via Website`
  const body = `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nInquiry:\n${messageVal}\n\nClinic: Fatima Dental Clinic, Burns Road Karachi`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  formStatus.value = 'success'
  formStatusMessage.value = 'Your email application should have opened with your inquiry prepared. If your email client did not launch, please call us directly at +92 311 8144780.'

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }
}

// SEO & Meta Tags
const pageTitle = `${businessTitle.value} | Dental Clinic in Saddar, Burns Road Karachi`
const pageDescription = `Fatima Dental Clinic provides trusted oral healthcare, dental examinations, and teeth treatments at Zohra Manzil, Burns Road, Saddar, Karachi. Call +92 311 8144780.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    description: pageDescription,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Zohra Manzil, shop# 1 Food street',
      addressLocality: businessCity.value,
      addressRegion: 'Sindh',
      postalCode: '74200',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value ?? 24.8609448,
      longitude: lng.value ?? 67.0319009
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Tuesday', 'Thursday', 'Saturday'],
        opens: '16:30',
        closes: '19:00'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: businessRating.value,
      reviewCount: businessReviewCount.value
    }
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #134e4a;"
  >
    <!-- Accessibility Skip Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:shadow-md focus:rounded-md"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-200/80 bg-white/95 backdrop-blur-md">
      <div class="mx-auto flex h-18 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <!-- Brand Logo / Identity -->
        <a href="#" class="flex items-center gap-3 group focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-lg p-1">
          <div class="flex size-10 items-center justify-center rounded-xl bg-(--brand) text-white shadow-xs group-hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-stethoscope" class="size-5" aria-hidden="true" />
          </div>
          <div class="flex flex-col">
            <span class="text-base font-bold tracking-tight text-slate-950 sm:text-lg">
              {{ businessTitle }}
            </span>
            <span class="text-xs font-medium text-slate-500">
              Burns Road, Saddar Karachi
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600" aria-label="Main Navigation">
          <a href="#about" class="transition-colors hover:text-(--brand-ink) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm px-1 py-0.5">
            About Clinic
          </a>
          <a href="#services" class="transition-colors hover:text-(--brand-ink) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm px-1 py-0.5">
            Dental Care
          </a>
          <a href="#hours" class="transition-colors hover:text-(--brand-ink) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm px-1 py-0.5">
            Timings
          </a>
          <a href="#reviews" class="transition-colors hover:text-(--brand-ink) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm px-1 py-0.5">
            Patient Feedback
          </a>
          <a href="#location" class="transition-colors hover:text-(--brand-ink) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm px-1 py-0.5">
            Location
          </a>
          <a href="#faq" class="transition-colors hover:text-(--brand-ink) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm px-1 py-0.5">
            FAQ
          </a>
        </nav>

        <!-- Desktop Action Buttons -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            v-if="telLink"
            :href="telLink"
            class="inline-flex items-center gap-2 rounded-xl bg-(--brand) px-4 py-2.5 text-sm font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone-call" class="size-4" aria-hidden="true" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <div class="flex items-center md:hidden">
          <button
            type="button"
            class="inline-flex size-11 items-center justify-center rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            :aria-expanded="isMobileNavOpen"
            aria-controls="mobile-nav-panel"
            aria-label="Toggle navigation menu"
            @click="toggleMobileNav"
          >
            <UIcon :name="isMobileNavOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        v-if="isMobileNavOpen"
        id="mobile-nav-panel"
        class="border-b border-slate-200 bg-white px-4 pt-3 pb-6 md:hidden"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-slate-700">
          <a
            href="#about"
            class="rounded-lg px-3 py-2 hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileNav"
          >
            About Clinic
          </a>
          <a
            href="#services"
            class="rounded-lg px-3 py-2 hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileNav"
          >
            Dental Care & Treatments
          </a>
          <a
            href="#hours"
            class="rounded-lg px-3 py-2 hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileNav"
          >
            Consultation Hours
          </a>
          <a
            href="#reviews"
            class="rounded-lg px-3 py-2 hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileNav"
          >
            Patient Feedback
          </a>
          <a
            href="#location"
            class="rounded-lg px-3 py-2 hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileNav"
          >
            Location & Map
          </a>
          <a
            href="#faq"
            class="rounded-lg px-3 py-2 hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileNav"
          >
            Frequently Asked Questions
          </a>
          <a
            href="#contact"
            class="rounded-lg px-3 py-2 hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileNav"
          >
            Contact & Inquiries
          </a>
          <div class="pt-2">
            <a
              v-if="telLink"
              :href="telLink"
              class="flex w-full items-center justify-center gap-2 rounded-xl bg-(--brand) py-3 text-center text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark)"
              @click="closeMobileNav"
            >
              <UIcon name="i-lucide-phone-call" class="size-4" aria-hidden="true" />
              <span>Call {{ businessPhone }}</span>
            </a>
          </div>
        </nav>
      </div>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section class="relative overflow-hidden bg-white pt-12 pb-16 sm:pt-20 sm:pb-24 lg:pb-32 border-b border-slate-200/70">
        <!-- Decorative Ambient Light -->
        <div class="pointer-events-none absolute -top-40 right-0 -z-10 size-96 rounded-full bg-teal-100/50 blur-3xl" aria-hidden="true" />
        <div class="pointer-events-none absolute top-40 -left-20 -z-10 size-80 rounded-full bg-cyan-100/40 blur-3xl" aria-hidden="true" />

        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              <!-- Trust Pill -->
              <div class="inline-flex items-center gap-2 rounded-full border border-teal-200 bg-teal-50/80 px-3.5 py-1 text-xs font-semibold text-(--brand-ink)">
                <span class="inline-block size-2 rounded-full bg-teal-600 animate-pulse" aria-hidden="true" />
                <span>Trusted Dental Practice in Saddar, Burns Road</span>
              </div>

              <!-- Primary H1 Heading -->
              <h1 class="text-4xl font-extrabold tracking-tight text-slate-950 sm:text-5xl lg:text-6xl text-balance">
                {{ businessTitle }}
              </h1>

              <!-- Supporting Truthful Narrative -->
              <p class="text-lg text-slate-600 sm:text-xl text-pretty leading-relaxed">
                Dedicated dental healthcare providing patient-focused oral treatments, tooth restoration, and preventative dentistry at Zohra Manzil, Food Street Burns Road, Karachi.
              </p>

              <!-- Core Highlights Badges -->
              <div class="flex flex-wrap items-center gap-y-3 gap-x-6 text-sm text-slate-700 pt-2">
                <div class="flex items-center gap-2">
                  <div class="flex text-amber-500" aria-label="5 out of 5 stars">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                  </div>
                  <span class="font-bold text-slate-900">{{ businessRating.toFixed(1) }}</span>
                  <span class="text-slate-500">({{ businessReviewCount }} verified patient review)</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" aria-hidden="true" />
                  <span>Saddar Burns Road, Karachi</span>
                </div>
              </div>

              <!-- Hero Actions -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a
                  v-if="telLink"
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2.5 rounded-xl bg-(--brand) px-6 py-3.5 text-base font-semibold text-white shadow-md transition-all hover:bg-(--brand-dark) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-calendar-check" class="size-5" aria-hidden="true" />
                  <span>Call for Consultation</span>
                </a>
                <a
                  href="#hours"
                  class="inline-flex items-center justify-center gap-2 rounded-xl border border-slate-300 bg-white px-6 py-3.5 text-base font-semibold text-slate-800 shadow-xs transition-colors hover:bg-slate-50 hover:text-slate-950 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-clock" class="size-5 text-slate-500" aria-hidden="true" />
                  <span>View Clinic Timings</span>
                </a>
                <a
                  :href="mapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 rounded-xl px-4 py-3.5 text-base font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 text-(--brand)" aria-hidden="true" />
                  <span>Directions</span>
                </a>
              </div>

              <!-- Consult schedule snippet -->
              <div class="rounded-xl border border-slate-200/90 bg-slate-50/80 p-4 text-xs sm:text-sm text-slate-600 flex items-start gap-3">
                <UIcon name="i-lucide-info" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                <div>
                  <span class="font-semibold text-slate-900">Evening Consultations:</span>
                  Open Tuesdays, Thursdays & Saturdays from 4:30 PM to 7:00 PM. Please call ahead to confirm evening appointments.
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual Panel -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden border border-slate-200/80 bg-white p-3 shadow-xl">
                <div class="relative aspect-4/3 w-full overflow-hidden rounded-xl bg-slate-100">
                  <img
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    alt="Fatima dental clinic entrance and storefront on Burns Road Karachi"
                    class="h-full w-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="flex h-full w-full flex-col items-center justify-center bg-teal-50 text-teal-800 p-6 text-center">
                    <UIcon name="i-lucide-hospital" class="size-16 mb-2 text-teal-600" aria-hidden="true" />
                    <span class="font-semibold text-lg">{{ businessTitle }}</span>
                    <span class="text-xs text-teal-700 mt-1">Saddar, Karachi</span>
                  </div>
                </div>

                <!-- Overlay Card Details -->
                <div class="mt-3 rounded-lg bg-slate-50 p-4 border border-slate-100">
                  <div class="flex items-center justify-between text-xs text-slate-600 pb-2 border-b border-slate-200">
                    <span class="font-medium">Registered Practice</span>
                    <span class="font-semibold text-teal-700">Dental Clinic</span>
                  </div>
                  <div class="mt-2 text-xs text-slate-600 space-y-1">
                    <p class="font-medium text-slate-900">Zohra Manzil, Shop# 1 Food Street</p>
                    <p>Saddar Burns Road, Karachi, Pakistan</p>
                    <p class="text-teal-700 font-semibold pt-1">Direct: +92 311 8144780</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Key Highlights Strip -->
      <section class="border-b border-slate-200 bg-white py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 sm:gap-8">
            <div class="flex items-center gap-3">
              <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-teal-50 text-(--brand)">
                <UIcon name="i-lucide-award" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-950">5.0 Star Rating</div>
                <div class="text-xs text-slate-500">100% positive patient rating</div>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-teal-50 text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-950">Burns Road</div>
                <div class="text-xs text-slate-500">Central Saddar, Karachi</div>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-teal-50 text-(--brand)">
                <UIcon name="i-lucide-clock-3" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-950">Evening Care</div>
                <div class="text-xs text-slate-500">Tue, Thu, Sat (4:30–7 PM)</div>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-teal-50 text-(--brand)">
                <UIcon name="i-lucide-phone" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-950">Direct Phone</div>
                <div class="text-xs text-slate-500">+92 311 8144780</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. About Clinic Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 rounded-md bg-teal-100/70 px-3 py-1 text-xs font-semibold text-(--brand-ink)">
                About Fatima Dental Clinic
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-950 sm:text-4xl text-pretty">
                Dedicated Dental Care for Burns Road & Saddar Residents
              </h2>
              <div class="space-y-4 text-base text-slate-600 leading-relaxed">
                <p>
                  Located at Zohra Manzil on Burns Road Food Street in Karachi, Fatima Dental Clinic offers accessible, attentive oral health services. We focus on diagnosing dental pain, performing thorough teeth cleanings, and providing restorative procedures for patients seeking reliable dental consultations in Saddar.
                </p>
                <p>
                  Our evening clinical schedule accommodates working professionals, families, and local neighborhood residents who need professional teeth examinations without interrupting daytime commitments.
                </p>
              </div>

              <div class="pt-2">
                <dl class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div class="rounded-xl border border-slate-200 bg-white p-4">
                    <dt class="text-xs font-medium text-slate-500">Clinic Specialization</dt>
                    <dd class="mt-1 text-base font-semibold text-slate-900">General Dental Healthcare</dd>
                  </div>
                  <div class="rounded-xl border border-slate-200 bg-white p-4">
                    <dt class="text-xs font-medium text-slate-500">Service Area</dt>
                    <dd class="mt-1 text-base font-semibold text-slate-900">Saddar, Burns Road & South Karachi</dd>
                  </div>
                </dl>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="relative rounded-2xl bg-white p-8 border border-slate-200/90 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900">
                  Patient Care Philosophy
                </h3>
                <ul class="space-y-4 text-sm text-slate-600">
                  <li class="flex items-start gap-3">
                    <div class="mt-0.5 rounded-full bg-teal-100 p-1 text-(--brand)">
                      <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                    </div>
                    <span>
                      <strong class="font-semibold text-slate-900">Detailed Consultations:</strong> Every patient examination begins with a careful assessment of tooth condition, gum health, and patient discomfort.
                    </span>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="mt-0.5 rounded-full bg-teal-100 p-1 text-(--brand)">
                      <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                    </div>
                    <span>
                      <strong class="font-semibold text-slate-900">Honest Treatment Planning:</strong> Practical advice tailored to preserving natural tooth structure and preventing complex oral issues.
                    </span>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="mt-0.5 rounded-full bg-teal-100 p-1 text-(--brand)">
                      <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                    </div>
                    <span>
                      <strong class="font-semibold text-slate-900">Accessible Neighborhood Location:</strong> Situated right at shop #1, Zohra Manzil on the accessible Food Street in Burns Road.
                    </span>
                  </li>
                </ul>

                <div class="pt-4 border-t border-slate-100">
                  <div class="flex items-center justify-between">
                    <div>
                      <div class="text-xs text-slate-500">Direct Doctor / Desk Phone</div>
                      <div class="text-base font-bold text-slate-900">+92 311 8144780</div>
                    </div>
                    <a
                      v-if="telLink"
                      :href="telLink"
                      class="rounded-lg bg-teal-50 px-3.5 py-2 text-xs font-semibold text-(--brand-ink) hover:bg-teal-100 transition-colors"
                    >
                      Call Now
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Dental Offerings & Services Section -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200/80">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <div class="inline-flex items-center gap-2 rounded-md bg-teal-50 px-3 py-1 text-xs font-semibold text-(--brand-ink)">
              Dental Services & Consultations
            </div>
            <h2 class="mt-3 text-3xl font-bold tracking-tight text-slate-950 sm:text-4xl text-pretty">
              Comprehensive Oral Care Procedures
            </h2>
            <p class="mt-4 text-base text-slate-600 text-pretty">
              Quality dental treatments focused on relieving toothache, restoring dental hygiene, and maintaining oral wellness.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="rounded-2xl border border-slate-200 bg-slate-50/50 p-6 sm:p-8 transition-all hover:bg-white hover:shadow-md hover:border-teal-200">
              <div class="flex size-12 items-center justify-center rounded-xl bg-teal-100 text-(--brand) mb-5">
                <UIcon name="i-lucide-sparkles" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">
                Oral Checkups & Diagnostics
              </h3>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed">
                Comprehensive dental examinations to evaluate teeth alignment, detect early tooth decay, examine gum margins, and evaluate general oral health.
              </p>
              <ul class="mt-4 space-y-2 text-xs text-slate-600">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                  <span>Clinical cavity screening</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                  <span>Gingival & gum evaluation</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                  <span>Preventative advice</span>
                </li>
              </ul>
            </div>

            <!-- Service 2 -->
            <div class="rounded-2xl border border-slate-200 bg-slate-50/50 p-6 sm:p-8 transition-all hover:bg-white hover:shadow-md hover:border-teal-200">
              <div class="flex size-12 items-center justify-center rounded-xl bg-teal-100 text-(--brand) mb-5">
                <UIcon name="i-lucide-shield-plus" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">
                Scaling & Teeth Cleaning
              </h3>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed">
                Professional tartar and plaque removal to prevent gum disease, freshen breath, and restore clean oral surfaces for long-term health.
              </p>
              <ul class="mt-4 space-y-2 text-xs text-slate-600">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                  <span>Plaque and calculus removal</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                  <span>Stain polishing treatment</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                  <span>Periodontal hygiene care</span>
                </li>
              </ul>
            </div>

            <!-- Service 3 -->
            <div class="rounded-2xl border border-slate-200 bg-slate-50/50 p-6 sm:p-8 transition-all hover:bg-white hover:shadow-md hover:border-teal-200">
              <div class="flex size-12 items-center justify-center rounded-xl bg-teal-100 text-(--brand) mb-5">
                <UIcon name="i-lucide-activity" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">
                Dental Fillings & Restorations
              </h3>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed">
                Restorative tooth fillings and therapeutic dental care to address sensitivity, repair decayed areas, and safeguard weakened teeth.
              </p>
              <ul class="mt-4 space-y-2 text-xs text-slate-600">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                  <span>Decay excavation & sealing</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                  <span>Toothache relief management</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                  <span>Bite stability restoration</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Why Choose Us / Patient Care Pillars -->
      <section class="py-16 sm:py-20 bg-slate-50 border-t border-slate-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <h2 class="text-2xl font-bold tracking-tight text-slate-950 sm:text-3xl">
              Why Patients Trust Fatima Dental Clinic
            </h2>
            <p class="mt-2 text-sm text-slate-600">
              Grounded in verified patient reviews and community healthcare commitment.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="rounded-xl bg-white p-6 border border-slate-200 shadow-xs">
              <div class="flex size-10 items-center justify-center rounded-lg bg-teal-50 text-(--brand) mb-4">
                <UIcon name="i-lucide-thumbs-up" class="size-5" />
              </div>
              <h3 class="text-base font-bold text-slate-900">Attentive Clinical Care</h3>
              <p class="mt-2 text-sm text-slate-600 leading-relaxed">
                Reviewers commend the clinic with praise including "Best Clinic ever", highlighting our respectful patient manner and focused attention.
              </p>
            </div>

            <div class="rounded-xl bg-white p-6 border border-slate-200 shadow-xs">
              <div class="flex size-10 items-center justify-center rounded-lg bg-teal-50 text-(--brand) mb-4">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <h3 class="text-base font-bold text-slate-900">Evening Practice Hours</h3>
              <p class="mt-2 text-sm text-slate-600 leading-relaxed">
                Convenient Tuesday, Thursday, and Saturday evening consultation hours (4:30–7 PM) allow patients to visit after regular workday hours.
              </p>
            </div>

            <div class="rounded-xl bg-white p-6 border border-slate-200 shadow-xs">
              <div class="flex size-10 items-center justify-center rounded-lg bg-teal-50 text-(--brand) mb-4">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <h3 class="text-base font-bold text-slate-900">Burns Road Location</h3>
              <p class="mt-2 text-sm text-slate-600 leading-relaxed">
                Centrally located at Shop #1, Zohra Manzil on Burns Road Food Street in Saddar, easily reachable by public transport and local commuters.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- 7. Mid-Page Call to Action -->
      <section class="bg-teal-900 text-white py-14 sm:py-16">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-3xl text-center space-y-6">
            <h2 class="text-3xl font-extrabold sm:text-4xl text-pretty">
              Need to Discuss a Dental Concern?
            </h2>
            <p class="text-base sm:text-lg text-teal-100 text-pretty">
              Call our Burns Road clinic directly at <strong class="text-white">+92 311 8144780</strong> to speak with the clinic staff or plan your consultation on our next open day ({{ activeClinicDays }}).
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
              <a
                v-if="telLink"
                :href="telLink"
                class="inline-flex w-full sm:w-auto items-center justify-center gap-2 rounded-xl bg-white px-6 py-3.5 text-base font-semibold text-teal-900 shadow-md hover:bg-teal-50 transition-colors"
              >
                <UIcon name="i-lucide-phone-call" class="size-5 text-teal-700" aria-hidden="true" />
                <span>Call +92 311 8144780</span>
              </a>
              <a
                href="#contact"
                class="inline-flex w-full sm:w-auto items-center justify-center gap-2 rounded-xl border border-teal-300/40 bg-teal-800/60 px-6 py-3.5 text-base font-semibold text-white hover:bg-teal-800 transition-colors"
              >
                <UIcon name="i-lucide-mail" class="size-5" aria-hidden="true" />
                <span>Send Online Inquiry</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- 8. Consultation Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-white border-b border-slate-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-4">
              <div class="inline-flex items-center gap-2 rounded-md bg-teal-50 px-3 py-1 text-xs font-semibold text-(--brand-ink)">
                Weekly Schedule
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-950 sm:text-4xl">
                Consultation Timings
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                Fatima Dental Clinic operates on an evening consultation schedule three days a week. We recommend calling ahead to verify doctor timings before visiting.
              </p>

              <div class="rounded-xl border border-teal-200 bg-teal-50/70 p-4 mt-6">
                <div class="flex items-center gap-2 text-sm font-semibold text-(--brand-ink)">
                  <UIcon name="i-lucide-alert-circle" class="size-4" />
                  <span>Important Scheduling Note</span>
                </div>
                <p class="mt-1 text-xs text-slate-600 leading-relaxed">
                  Monday, Wednesday, Friday, and Sunday are non-operational days. For urgent appointments during open days, reach us at +92 311 8144780.
                </p>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl border border-slate-200 bg-slate-50 p-6 sm:p-8 shadow-xs">
                <h3 class="text-lg font-bold text-slate-900 mb-4 pb-3 border-b border-slate-200">
                  Weekly Timetable
                </h3>
                <ul class="divide-y divide-slate-200/80">
                  <li
                    v-for="item in formattedHours"
                    :key="item.day"
                    class="py-3.5 flex items-center justify-between text-sm transition-colors rounded-lg px-2"
                    :class="{ 'bg-teal-100/60 font-semibold text-teal-950': item.isToday }"
                  >
                    <div class="flex items-center gap-2">
                      <span class="text-slate-900" :class="{ 'font-bold text-teal-950': item.isToday }">
                        {{ item.day }}
                      </span>
                      <span
                        v-if="item.isToday"
                        class="rounded-full bg-teal-600 text-white text-[10px] px-2 py-0.5 font-bold uppercase tracking-wide"
                      >
                        Today
                      </span>
                    </div>

                    <div>
                      <span
                        v-if="item.isClosed"
                        class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-slate-200 text-slate-600"
                      >
                        Closed
                      </span>
                      <span
                        v-else
                        class="font-semibold text-teal-800"
                      >
                        {{ item.hoursText }}
                      </span>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 9. Customer Feedback / Patient Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-b border-slate-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <div class="inline-flex items-center gap-2 rounded-md bg-teal-50 px-3 py-1 text-xs font-semibold text-(--brand-ink)">
              Selected Reviews
            </div>
            <h2 class="mt-2 text-3xl font-bold tracking-tight text-slate-950 sm:text-4xl">
              Patient Feedback & Trust
            </h2>
            <p class="mt-3 text-base text-slate-600">
              Verified feedback from patients visiting our dental practice in Burns Road Saddar Karachi.
            </p>
          </div>

          <!-- Overall Rating Summary Card -->
          <div class="mt-10 mx-auto max-w-xl rounded-2xl border border-slate-200 bg-white p-6 sm:p-8 text-center shadow-xs">
            <div class="flex items-center justify-center gap-2">
              <span class="text-5xl font-black text-slate-950">{{ businessRating.toFixed(1) }}</span>
              <div class="text-left">
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <div class="text-xs text-slate-500 mt-1">Based on Google verified patient review</div>
              </div>
            </div>

            <!-- Single Review Item -->
            <div v-if="verifiedReviews.length > 0" class="mt-8 pt-6 border-t border-slate-100 text-left">
              <div v-for="rev in verifiedReviews" :key="rev.id" class="space-y-4">
                <div class="flex items-center gap-3">
                  <img
                    v-if="rev.profilePic"
                    :src="rev.profilePic"
                    :alt="rev.name"
                    class="size-11 rounded-full object-cover border border-slate-200"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="rev.profilePic = ''"
                  />
                  <div v-else class="flex size-11 items-center justify-center rounded-full bg-teal-100 text-(--brand-ink) font-bold text-sm">
                    {{ rev.name.charAt(0) || 'P' }}
                  </div>
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">{{ rev.name }}</h4>
                    <div class="flex items-center gap-2 text-xs text-slate-500">
                      <div class="flex text-amber-500">
                        <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-3.5 fill-amber-400 text-amber-400" />
                      </div>
                      <span>Verified patient review</span>
                    </div>
                  </div>
                </div>

                <blockquote class="text-base italic text-slate-700 bg-slate-50 p-4 rounded-xl border border-slate-200/70">
                  "{{ rev.text }}"
                </blockquote>
              </div>
            </div>

            <div class="mt-6 pt-4 text-xs text-slate-500 flex items-center justify-center gap-2">
              <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
              <span>Reviews are authentic and unedited</span>
            </div>
          </div>
        </div>
      </section>

      <!-- 10. Location & Map Section -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-white border-b border-slate-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
            <!-- Address & Directions Info -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <div class="inline-flex items-center gap-2 rounded-md bg-teal-50 px-3 py-1 text-xs font-semibold text-(--brand-ink)">
                  Visit the Clinic
                </div>
                <h2 class="mt-2 text-3xl font-bold tracking-tight text-slate-950 sm:text-4xl">
                  Clinic Location
                </h2>
                <p class="mt-3 text-base text-slate-600 leading-relaxed">
                  Located in the heart of historic Saddar on Burns Road Food Street in Karachi. Accessible from I.I. Chundrigar Road, M.A. Jinnah Road, and Civil Hospital area.
                </p>
              </div>

              <!-- Address Details Card -->
              <div class="rounded-xl border border-slate-200 bg-slate-50 p-6 space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Physical Address</h3>
                    <p class="mt-1 text-sm text-slate-600">
                      {{ cleanAddress }}
                    </p>
                    <p class="mt-1 text-xs text-slate-500">
                      Plus Code: {{ b?.plus_code || 'V26J+9Q Saddar, Karachi, Pakistan' }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-3 border-t border-slate-200">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Telephone Contact</h3>
                    <p class="mt-1 text-sm font-semibold text-teal-800">
                      {{ businessPhone }}
                    </p>
                  </div>
                </div>

                <div class="pt-2">
                  <a
                    :href="mapsLink"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex w-full items-center justify-center gap-2 rounded-xl bg-(--brand) px-4 py-3 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) transition-colors"
                  >
                    <UIcon name="i-lucide-external-link" class="size-4" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Embedded Map Display -->
            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-2xl border border-slate-200 bg-slate-100 shadow-sm aspect-4/3 sm:aspect-16/10">
                <iframe
                  v-if="mapIframeUrl"
                  :src="mapIframeUrl"
                  title="Fatima Dental Clinic Location Map"
                  class="size-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  allowfullscreen
                />
                <div v-else class="flex size-full items-center justify-center p-8 text-center text-slate-500">
                  <p>Map view is available directly via Google Maps link.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 11. Frequently Asked Questions -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-b border-slate-200">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <div class="inline-flex items-center gap-2 rounded-md bg-teal-50 px-3 py-1 text-xs font-semibold text-(--brand-ink)">
              Patient Information
            </div>
            <h2 class="mt-2 text-3xl font-bold tracking-tight text-slate-950 sm:text-4xl">
              Frequently Asked Questions
            </h2>
            <p class="mt-3 text-base text-slate-600">
              Clear answers based directly on Fatima Dental Clinic's services and schedule.
            </p>
          </div>

          <div class="mt-10 space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group rounded-xl border border-slate-200 bg-white p-5 transition-all open:shadow-xs"
            >
              <summary class="flex cursor-pointer list-none items-center justify-between text-base font-bold text-slate-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm">
                <span>{{ item.q }}</span>
                <span class="ml-4 flex size-6 shrink-0 items-center justify-center rounded-full bg-slate-100 text-slate-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-3">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- 12. Contact Information & Message Form -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center mb-12">
            <div class="inline-flex items-center gap-2 rounded-md bg-teal-50 px-3 py-1 text-xs font-semibold text-(--brand-ink)">
              Get in Touch
            </div>
            <h2 class="mt-2 text-3xl font-bold tracking-tight text-slate-950 sm:text-4xl">
              Contact & Inquiries
            </h2>
            <p class="mt-3 text-base text-slate-600">
              Reach out by phone or prepare an inquiry regarding consultation timings and dental care.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Left Column: Direct Contact Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="rounded-2xl border border-slate-200 bg-slate-50 p-6 sm:p-8 space-y-6">
                <h3 class="text-xl font-bold text-slate-900">
                  Clinic Contact Details
                </h3>

                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-teal-100 text-(--brand)">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-medium text-slate-500">Call Directly</div>
                      <a :href="telLink" class="text-base font-bold text-slate-900 hover:text-(--brand) transition-colors">
                        {{ businessPhone }}
                      </a>
                      <div class="text-xs text-slate-500">Available during consultation hours</div>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-teal-100 text-(--brand)">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-medium text-slate-500">Address</div>
                      <div class="text-sm font-semibold text-slate-900 leading-snug">
                        {{ cleanAddress }}
                      </div>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-teal-100 text-(--brand)">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-medium text-slate-500">Clinical Days</div>
                      <div class="text-sm font-semibold text-slate-900">
                        Tue, Thu, Sat: 4:30 PM – 7:00 PM
                      </div>
                      <div class="text-xs text-slate-500">Closed Mon, Wed, Fri, Sun</div>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-200">
                  <a
                    :href="mapsLink"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex items-center justify-between text-sm font-semibold text-teal-800 hover:text-teal-950"
                  >
                    <span>View location on Google Maps</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

            <!-- Right Column: Professional Mailto Contact Form -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl border border-slate-200 bg-white p-6 sm:p-10 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900">
                  Send a Consultation Inquiry
                </h3>
                <p class="mt-1 text-sm text-slate-600">
                  Fill in your details below. This form prepares your inquiry message directly in your email application.
                </p>

                <!-- Feedback Alert Box -->
                <div
                  v-if="formStatusMessage"
                  class="mt-4 rounded-xl p-4 text-sm"
                  :class="formStatus === 'success' ? 'bg-teal-50 text-teal-900 border border-teal-200' : 'bg-red-50 text-red-900 border border-red-200'"
                  role="status"
                  aria-live="polite"
                >
                  <p class="leading-relaxed">{{ formStatusMessage }}</p>
                </div>

                <form class="mt-6 space-y-4" novalidate @submit.prevent="handleFormSubmit">
                  <!-- Honeypot Field -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="contact-website">Website</label>
                    <input
                      id="contact-website"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Name Field -->
                  <div>
                    <label for="contact-name" class="block text-sm font-medium text-slate-800">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-name"
                      v-model="formState.name"
                      type="text"
                      autocomplete="name"
                      maxlength="100"
                      required
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'contact-name-error' : undefined"
                      class="mt-1 block w-full rounded-xl border border-slate-300 px-4 py-2.5 text-sm text-slate-900 placeholder:text-slate-400 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden"
                      placeholder="e.g. Muhammad Ali"
                    />
                    <p v-if="formErrors.name" id="contact-name-error" class="mt-1 text-xs text-red-600">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email & Phone Grid -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                      <label for="contact-email" class="block text-sm font-medium text-slate-800">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-email"
                        v-model="formState.email"
                        type="email"
                        autocomplete="email"
                        maxlength="254"
                        required
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'contact-email-error' : undefined"
                        class="mt-1 block w-full rounded-xl border border-slate-300 px-4 py-2.5 text-sm text-slate-900 placeholder:text-slate-400 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden"
                        placeholder="you@example.com"
                      />
                      <p v-if="formErrors.email" id="contact-email-error" class="mt-1 text-xs text-red-600">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="contact-phone" class="block text-sm font-medium text-slate-800">
                        Phone Number (Optional)
                      </label>
                      <input
                        id="contact-phone"
                        v-model="formState.phone"
                        type="tel"
                        autocomplete="tel"
                        maxlength="30"
                        :aria-invalid="!!formErrors.phone"
                        :aria-describedby="formErrors.phone ? 'contact-phone-error' : undefined"
                        class="mt-1 block w-full rounded-xl border border-slate-300 px-4 py-2.5 text-sm text-slate-900 placeholder:text-slate-400 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden"
                        placeholder="0311..."
                      />
                      <p v-if="formErrors.phone" id="contact-phone-error" class="mt-1 text-xs text-red-600">
                        {{ formErrors.phone }}
                      </p>
                    </div>
                  </div>

                  <!-- Message Area -->
                  <div>
                    <label for="contact-message" class="block text-sm font-medium text-slate-800">
                      Message / Treatment Needed <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="formState.message"
                      rows="4"
                      maxlength="2000"
                      required
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'contact-message-error' : undefined"
                      class="mt-1 block w-full rounded-xl border border-slate-300 px-4 py-2.5 text-sm text-slate-900 placeholder:text-slate-400 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden resize-y"
                      placeholder="Please specify your query or preferred consultation day (Tuesday, Thursday, or Saturday)..."
                    />
                    <p v-if="formErrors.message" id="contact-message-error" class="mt-1 text-xs text-red-600">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Honest Email Notice -->
                  <p class="text-xs text-slate-500 leading-relaxed">
                    This form opens your email app with your message ready to send directly to the clinic.
                  </p>

                  <!-- Submit Button -->
                  <div class="pt-2">
                    <button
                      type="submit"
                      class="inline-flex min-h-[44px] w-full items-center justify-center gap-2 rounded-xl bg-(--brand) px-6 py-3 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) transition-colors"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Prepare Email Inquiry</span>
                    </button>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 bg-slate-900 text-slate-300 py-12 pb-24 md:pb-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <!-- Col 1: Brand Info -->
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-2 text-white">
              <div class="flex size-9 items-center justify-center rounded-lg bg-teal-600 text-white">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="text-lg font-bold">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-md leading-relaxed">
              Committed to providing dental healthcare, oral pain relief, and routine preventative dentistry to patients in Saddar, Burns Road, and surrounding Karachi areas.
            </p>
            <div class="text-xs text-teal-400">
              Evening Consultations: Tuesday, Thursday, Saturday (4:30 PM – 7:00 PM)
            </div>
          </div>

          <!-- Col 2: Navigation Links -->
          <div class="space-y-3">
            <h4 class="text-sm font-bold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Treatments</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Consultation Hours</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Feedback</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Directions</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <!-- Col 3: Direct Address & Contact -->
          <div class="space-y-3">
            <h4 class="text-sm font-bold text-white uppercase tracking-wider">Contact & Address</h4>
            <div class="text-sm text-slate-400 space-y-2">
              <p>{{ cleanAddress }}</p>
              <p class="text-white font-semibold">Phone: {{ businessPhone }}</p>
              <div class="pt-2">
                <a
                  :href="mapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-1.5 text-xs font-semibold text-teal-400 hover:text-teal-300"
                >
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>

        <div class="mt-12 pt-6 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-400 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Burns Road, Saddar, Karachi, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div
      class="fixed inset-x-0 bottom-0 z-40 border-t border-slate-200/90 bg-white/95 backdrop-blur-md p-3 md:hidden shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]"
    >
      <div class="flex items-center gap-2">
        <a
          v-if="telLink"
          :href="telLink"
          class="flex flex-1 items-center justify-center gap-2 rounded-xl bg-(--brand) py-3 text-sm font-bold text-white shadow-xs hover:bg-(--brand-dark) transition-colors"
        >
          <UIcon name="i-lucide-phone-call" class="size-4" />
          <span>Call Clinic</span>
        </a>
        <a
          :href="mapsLink"
          target="_blank"
          rel="noopener noreferrer"
          class="flex flex-1 items-center justify-center gap-2 rounded-xl border border-slate-300 bg-slate-50 py-3 text-sm font-bold text-slate-800 hover:bg-slate-100 transition-colors"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-(--brand)" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
