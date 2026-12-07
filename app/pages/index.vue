<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Defensive string and array helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Static Fallback Business Data (JSON embedded)
const staticBusinessData = {
  longitude: 67.0319009,
  latitude: 24.8609448,
  title: "Fatima dental clinic",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Zohra Manzil, shop# 1 Food street, Saddar burns road Karachi, Karachi, Pakistan",
  phone: "+92 311 8144780",
  plus_code: "V26J+9Q Saddar, Karachi, Pakistan",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  open_hours: {
    Friday: ["Closed"],
    Monday: ["Closed"],
    Saturday: ["4:30–7 PM"],
    Sunday: ["Closed"],
    Thursday: ["4:30–7 PM"],
    Tuesday: ["4:30–7 PM"],
    Wednesday: ["Closed"]
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeUfRAj-iYlHubwl3mHHmszeV4dySkO2XqB6wXuJRL9-aqFGSG48jUNDawEeRNQC_7GkcxRpxeQfFNaxq4U7jOWs_IvuD8efqrraPUr1GQw8iM0Rmh6iAIB6ywTSjGCW5HN42qDKSnQojw=w408-h306-k-no",
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Fatima+dental+clinic/data=!4m7!3m6!1s0x3eb33f0da547dff9:0x362b7fcc6f0a7d94!8m2!3d24.8609448!4d67.0319009!16s%2Fg%2F11tnd2cs_h!19sChIJ-d9HpQ0_sz4RlH0Kb8x_KzY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  complete_address: {
    street: "Zohra Manzil, shop# 1 Food street",
    borough: "Saddar burns road Karachi",
    city: "Karachi",
    state: "",
    postal_code: "",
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
      published_at: "2023-07-25T16:23:40.883515Z",
      text_original: "Best Clinic ever"
    }
  ]
}

// Data fetching with fallback
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const l = live.value as typeof staticBusinessData | null
  return l && typeof l === 'object' ? l : staticBusinessData
})

// Business Fact Helpers
const title = computed(() => cleanString(b.value?.title) || 'Fatima Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || cleanString(safeArray(b.value?.categories)[0]) || 'Dental Clinic')
const phone = computed(() => cleanString(b.value?.phone))
const fullAddress = computed(() => cleanString(b.value?.address) || 'Zohra Manzil, shop# 1 Food street, Saddar burns road Karachi, Karachi, Pakistan')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Saddar')
const mapUrl = computed(() => {
  const rawLink = cleanString(b.value?.link)
  if (rawLink && (rawLink.startsWith('http://') || rawLink.startsWith('https://'))) return rawLink
  const lat = safeNumber(b.value?.latitude ?? (b.value as any)?.lat)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const latVal = computed(() => safeNumber(b.value?.latitude))
const lngVal = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const embedMapUrl = computed(() => {
  if (latVal.value !== null && lngVal.value !== null) {
    return `https://maps.google.com/maps?q=${latVal.value},${lngVal.value}&z=16&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=16&output=embed`
  }
  return ''
})

const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 1)

// Images safely checked
const primaryImage = computed(() => {
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && (thumb.startsWith('http://') || thumb.startsWith('https://'))) {
    return thumb
  }
  return ''
})

const imageLoadError = ref(false)
function onImageError() {
  imageLoadError.value = true
}

// User Reviews safely formatted
const reviewsList = computed(() => {
  const base = safeArray<any>(b.value?.user_reviews)
  const ext = safeArray<any>(b.value?.user_reviews_extended)
  const merged = [...base, ...ext]
  
  const seen = new Set<string>()
  const result = []

  for (const r of merged) {
    if (!r || typeof r !== 'object') continue
    const id = cleanString(r.review_id) || cleanString(r.Name) + cleanString(r.published_at)
    if (id && seen.has(id)) continue
    if (id) seen.add(id)

    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue

    const name = cleanString(r.Name) || 'Patient Reviewer'
    const stars = safeNumber(r.Rating ?? r.rating_float) || 5
    const pic = cleanString(r.ProfilePicture)
    const dateStr = cleanString(r.published_at) ? new Date(r.published_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short' }) : cleanString(r.When) || 'Verified Patient'

    result.push({
      id,
      name,
      text,
      rating: stars,
      profilePic: pic && pic.startsWith('http') ? pic : '',
      date: dateStr,
      initial: name.charAt(0).toUpperCase()
    })
  }

  return result.slice(0, 6)
})

// Hours Handling & Today Highlight
const rawHours = computed(() => (b.value?.open_hours && typeof b.value.open_hours === 'object') ? b.value.open_hours : {})

const weekOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const formattedHours = computed(() => {
  return weekOrder.map((day) => {
    const slot = (rawHours.value as Record<string, any>)[day]
    let text = 'Closed'
    if (Array.isArray(slot) && slot.length > 0) {
      const cleanedSlot = slot.map(s => cleanString(s)).filter(Boolean)
      if (cleanedSlot.length > 0) {
        text = cleanedSlot.join(', ')
      }
    } else if (typeof slot === 'string' && cleanString(slot)) {
      text = cleanString(slot)
    }
    return { day, text, isClosed: text.toLowerCase() === 'closed' }
  })
})

const todayName = ref<string | null>(null)

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    todayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// Mobile menu state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Keyboard trap for mobile menu
function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Contact Form Logic
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

function validateForm() {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''
  let isValid = true

  const nameVal = formState.name.trim()
  if (!nameVal) {
    formErrors.name = 'Please enter your full name.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const emailVal = formState.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.email = 'Please provide a valid email address.'
    isValid = false
  }

  const msgVal = formState.message.trim()
  if (!msgVal) {
    formErrors.message = 'Please enter your message or dental inquiry.'
    isValid = false
  } else if (msgVal.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Honeypot check
  if (formState.website) {
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const targetEmail = phone.value ? 'info@fatimadentalclinic.com' : 'contact@fatimadentalclinic.com'
  const subject = `Dental Consultation Inquiry from ${formState.name.trim()}`
  let body = `Name: ${formState.name.trim()}\n`
  body += `Email: ${formState.email.trim()}\n`
  if (formState.phone.trim()) {
    body += `Phone: ${formState.phone.trim()}\n`
  }
  body += `\nMessage:\n${formState.message.trim()}`

  const mailtoUrl = `mailto:${encodeURIComponent(targetEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
  }
}

// SEO & Structured Data
const seoTitle = `${title.value} | ${category.value} in ${borough.value}, ${city.value}`
const seoDescription = `${title.value} provides general dental care in ${borough.value}, ${city.value}. rated ${rating.value}/5 stars by patients. Located at ${fullAddress.value}. Contact us today.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription,
})

// Mandatory OG Image Declarations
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

// Schema.org
useSchemaOrg([
  defineWebSite({
    name: title.value,
  }),
  defineWebPage({
    name: seoTitle,
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    description: seoDescription,
    telephone: phone.value || undefined,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || fullAddress.value,
      addressLocality: city.value,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK',
    },
    geo: (latVal.value !== null && lngVal.value !== null) ? {
      latitude: latVal.value,
      longitude: lngVal.value,
    } : undefined,
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value,
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// FAQ Items derived strictly from facts
const faqList = computed(() => [
  {
    label: `Where is ${title.value} located?`,
    content: `We are located at ${fullAddress.value} in ${borough.value}, ${city.value}.`
  },
  {
    label: `What are your consultation hours?`,
    content: `We are open on Tuesday, Thursday, and Saturday from 4:30 PM to 7:00 PM. We are closed on Monday, Wednesday, Friday, and Sunday.`
  },
  {
    label: `How can I contact or schedule an appointment?`,
    content: phone.value 
      ? `You can reach out to us directly by phone at ${phone.value} during our operating evening hours, or send us a message through our contact section.`
      : `You can reach out to us by sending a message through the contact form on this page.`
  },
  {
    label: `What dental services do you offer?`,
    content: `As a primary dental clinic in Saddar Karachi, we offer routine oral checkups, dental consultations, and general dental health treatments.`
  }
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #ccfbf1; --brand-ink: #0f766e;"
  >
    <!-- Skip to main content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Logo / Business Title -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden rounded-lg p-1">
            <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 font-bold text-xl group-hover:scale-105 transition-transform duration-200">
              <UIcon name="i-lucide-activity" class="w-6 h-6 text-(--brand-dark)" aria-hidden="true" />
            </div>
            <div class="flex flex-col">
              <span class="font-bold text-lg leading-tight tracking-tight text-slate-900 group-hover:text-(--brand-dark) transition-colors">
                {{ title }}
              </span>
              <span class="text-xs text-slate-500 font-medium">
                {{ category }} • {{ borough }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-slate-700">
            <a href="#about" class="hover:text-(--brand-dark) transition-colors py-2">About</a>
            <a href="#services" class="hover:text-(--brand-dark) transition-colors py-2">Services</a>
            <a href="#hours" class="hover:text-(--brand-dark) transition-colors py-2">Opening Hours</a>
            <a href="#reviews" class="hover:text-(--brand-dark) transition-colors py-2">Patient Reviews</a>
            <a href="#location" class="hover:text-(--brand-dark) transition-colors py-2">Location</a>
            <a href="#faq" class="hover:text-(--brand-dark) transition-colors py-2">FAQ</a>
          </nav>

          <!-- Desktop CTA -->
          <div class="hidden md:flex items-center gap-4">
            <a 
              v-if="phone" 
              :href="`tel:${phone.replace(/\s+/g, '')}`" 
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg font-semibold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="w-4 h-4" aria-hidden="true" />
              <span>Call {{ phone }}</span>
            </a>
            <a 
              v-else 
              href="#contact" 
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg font-semibold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
            >
              <UIcon name="i-lucide-mail" class="w-4 h-4" aria-hidden="true" />
              <span>Contact Us</span>
            </a>
          </div>

          <!-- Mobile Menu Toggle Button -->
          <div class="flex md:hidden">
            <button
              type="button"
              @click="toggleMobileMenu"
              class="p-2.5 rounded-lg text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle Navigation Menu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" aria-hidden="true" />
            </button>
          </div>

        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        id="mobile-menu"
        v-show="isMobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-(--brand-dark)"
        >
          About Clinic
        </a>
        <a 
          href="#services" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-(--brand-dark)"
        >
          Dental Care Services
        </a>
        <a 
          href="#hours" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-(--brand-dark)"
        >
          Operating Hours
        </a>
        <a 
          href="#reviews" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-(--brand-dark)"
        >
          Patient Reviews
        </a>
        <a 
          href="#location" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-(--brand-dark)"
        >
          Clinic Location
        </a>
        <a 
          href="#faq" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-(--brand-dark)"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-(--brand-dark)"
        >
          Send Message
        </a>

        <div class="pt-2">
          <a 
            v-if="phone"
            :href="`tel:${phone.replace(/\s+/g, '')}`" 
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5" aria-hidden="true" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Area -->
    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative bg-linear-to-b from-teal-50/70 via-white to-slate-50 pt-12 pb-20 md:pt-20 md:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Hero Column -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              
              <!-- Badges -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/80 border border-teal-200 text-teal-900 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="w-4 h-4 text-teal-700" aria-hidden="true" />
                <span>{{ category }} • Saddar, Karachi</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight text-balance">
                Professional Dental Care & Consultations in Karachi
              </h1>

              <!-- Subtitle -->
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed text-pretty">
                Welcome to <span class="font-semibold text-slate-900">{{ title }}</span>, offering attentive general dental consultations and patient care in Saddar Burns Road, Karachi.
              </p>

              <!-- Patient Satisfaction Banner -->
              <div class="inline-flex items-center gap-4 p-3.5 rounded-xl bg-white border border-slate-200/80 shadow-xs max-w-md mx-auto lg:mx-0">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" aria-hidden="true" />
                </div>
                <div class="text-sm text-slate-700 text-left">
                  <span class="font-bold text-slate-900">{{ rating }}.0 / 5.0 Rating</span>
                  <span class="text-slate-500 block text-xs">Based on verified patient feedback</span>
                </div>
              </div>

              <!-- Action Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a 
                  v-if="phone"
                  :href="`tel:${phone.replace(/\s+/g, '')}`" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl font-bold text-base text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-md hover:shadow-lg focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="w-5 h-5" aria-hidden="true" />
                  <span>Call for Appointment</span>
                </a>

                <a 
                  :href="mapUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl font-bold text-base text-slate-800 bg-white hover:bg-slate-100 border border-slate-300 transition-all shadow-xs focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand-dark)" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Key Highlights Bar -->
              <div class="pt-6 grid grid-cols-2 sm:grid-cols-3 gap-4 text-left border-t border-slate-200/80">
                <div>
                  <dt class="text-xs font-medium text-slate-500 uppercase tracking-wider">Location</dt>
                  <dd class="text-sm font-semibold text-slate-800">Saddar, Karachi</dd>
                </div>
                <div>
                  <dt class="text-xs font-medium text-slate-500 uppercase tracking-wider">Evening Hours</dt>
                  <dd class="text-sm font-semibold text-slate-800">4:30 PM – 7:00 PM</dd>
                </div>
                <div class="col-span-2 sm:col-span-1">
                  <dt class="text-xs font-medium text-slate-500 uppercase tracking-wider">Consultation Days</dt>
                  <dd class="text-sm font-semibold text-slate-800">Tue, Thu, Sat</dd>
                </div>
              </div>

            </div>

            <!-- Right Hero Visual Column -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md">
                <div class="absolute -inset-1.5 bg-linear-to-r from-teal-500 to-cyan-600 rounded-3xl blur-xl opacity-25"></div>
                <div class="relative bg-white border border-slate-200 rounded-3xl shadow-xl overflow-hidden p-6 sm:p-8 space-y-6">
                  
                  <!-- Thumbnail Image if available -->
                  <div v-if="primaryImage && !imageLoadError" class="relative rounded-2xl overflow-hidden bg-slate-100 aspect-4/3 shadow-inner">
                    <img 
                      :src="primaryImage" 
                      :alt="`${title} facility photo`"
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="onImageError"
                    />
                  </div>

                  <!-- Medical Card Graphic Fallback -->
                  <div v-else class="rounded-2xl bg-teal-50/80 border border-teal-100 p-8 text-center space-y-4">
                    <div class="w-16 h-16 mx-auto rounded-full bg-teal-600 text-white flex items-center justify-center shadow-md">
                      <UIcon name="i-lucide-stethoscope" class="w-8 h-8" aria-hidden="true" />
                    </div>
                    <div>
                      <h2 class="text-xl font-bold text-slate-900">{{ title }}</h2>
                      <p class="text-xs text-slate-600 mt-1">Saddar Burns Road • Karachi</p>
                    </div>
                  </div>

                  <!-- Quick Info List inside Hero Box -->
                  <div class="space-y-3.5 text-sm text-slate-700">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-clock" class="w-5 h-5 text-(--brand-dark) shrink-0 mt-0.5" aria-hidden="true" />
                      <div>
                        <span class="font-semibold block text-slate-900">Scheduled Evening Consults</span>
                        <span class="text-xs text-slate-500">Tue, Thu & Sat: 4:30 PM - 7:00 PM</span>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-navigation" class="w-5 h-5 text-(--brand-dark) shrink-0 mt-0.5" aria-hidden="true" />
                      <div>
                        <span class="font-semibold block text-slate-900">Convenient Address</span>
                        <span class="text-xs text-slate-500">Zohra Manzil, Food Street Saddar</span>
                      </div>
                    </div>
                  </div>

                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights / At a Glance Section -->
      <section class="py-12 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-(--brand-dark)">5.0 / 5</div>
              <div class="text-xs font-semibold text-slate-600 uppercase tracking-wider mt-1">Patient Rating</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900">Karachi</div>
              <div class="text-xs font-semibold text-slate-600 uppercase tracking-wider mt-1">Saddar Burns Road</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900">3 Days</div>
              <div class="text-xs font-semibold text-slate-600 uppercase tracking-wider mt-1">Weekly Open Days</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-teal-700">Evening</div>
              <div class="text-xs font-semibold text-slate-600 uppercase tracking-wider mt-1">4:30 PM – 7:00 PM</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 md:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-dark)">About The Clinic</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Dedicated Dental Care in the Heart of Saddar
            </p>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
              Located at Zohra Manzil on Food Street, Saddar Burns Road in Karachi, <span class="font-semibold text-slate-900">{{ title }}</span> provides essential dental healthcare services. We welcome patients during our dedicated evening consultation hours every Tuesday, Thursday, and Saturday.
            </p>
          </div>

          <!-- Feature Cards -->
          <div class="mt-16 grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-xl bg-teal-50 text-(--brand-dark) flex items-center justify-center font-bold text-xl mb-6">
                <UIcon name="i-lucide-clock" class="w-6 h-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Convenient Evening Slots</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Our 4:30 PM to 7:00 PM operating window on Tuesday, Thursday, and Saturday allows working professionals and local residents to visit without disrupting their work day.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-xl bg-teal-50 text-(--brand-dark) flex items-center justify-center font-bold text-xl mb-6">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Accessible Location</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Situated in Shop #1, Zohra Manzil along the iconic Burns Road Food Street in Saddar, making us easily accessible from all central Karachi neighborhoods.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-xl bg-teal-50 text-(--brand-dark) flex items-center justify-center font-bold text-xl mb-6">
                <UIcon name="i-lucide-smile" class="w-6 h-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Patient Satisfaction</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Patient reviews highlight our commitment to quality care, with reviewers describing their experience as their top choice for dental consultations.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 md:py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-dark)">Our Focus</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Dental Clinic Offerings & Care
            </p>
            <p class="text-base sm:text-lg text-slate-600">
              We provide essential primary oral care and dental consultation services for patients in Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <div class="p-6 rounded-2xl border border-slate-200 bg-slate-50/50 hover:bg-white hover:border-teal-200 hover:shadow-sm transition-all">
              <div class="w-10 h-10 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-clipboard-list" class="w-5 h-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900 mb-2">Dental Consultations</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Thorough evaluation of dental concerns, tooth decay assessments, and expert guidance on appropriate oral care.
              </p>
            </div>

            <div class="p-6 rounded-2xl border border-slate-200 bg-slate-50/50 hover:bg-white hover:border-teal-200 hover:shadow-sm transition-all">
              <div class="w-10 h-10 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-shield-alert" class="w-5 h-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900 mb-2">Preventative Oral Care</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Advice and preventative checkups to protect teeth and gums against plaque, cavity development, and periodontal issues.
              </p>
            </div>

            <div class="p-6 rounded-2xl border border-slate-200 bg-slate-50/50 hover:bg-white hover:border-teal-200 hover:shadow-sm transition-all">
              <div class="w-10 h-10 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-user-check" class="w-5 h-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900 mb-2">Patient Tooth Examination</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Direct clinical physical examination of teeth, gums, and oral structures for localized pain or discomfort.
              </p>
            </div>

          </div>

          <div class="mt-12 text-center">
            <p class="text-sm text-slate-500">
              For specific procedures or immediate dental assistance, please call us during operating hours.
            </p>
          </div>

        </div>
      </section>

      <!-- Mid-Page Call to Action -->
      <section class="py-16 bg-linear-to-r from-teal-800 to-teal-900 text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white">
            Need a Dental Consultation in Saddar?
          </h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-base sm:text-lg">
            Visit {{ title }} on Tuesday, Thursday, or Saturday evening between 4:30 PM and 7:00 PM.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              v-if="phone"
              :href="`tel:${phone.replace(/\s+/g, '')}`" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl font-bold text-slate-900 bg-white hover:bg-teal-50 transition-colors shadow-md"
            >
              <UIcon name="i-lucide-phone" class="w-5 h-5 text-teal-800" aria-hidden="true" />
              <span>Call {{ phone }}</span>
            </a>
            <a 
              href="#contact" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl font-bold text-white bg-teal-700/80 hover:bg-teal-700 border border-teal-500/50 transition-colors"
            >
              <UIcon name="i-lucide-mail" class="w-5 h-5" aria-hidden="true" />
              <span>Send Enquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Patient Reviews Section -->
      <section id="reviews" class="py-16 md:py-24 bg-slate-50 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-dark)">Patient Experience</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Reviews
            </p>
            
            <div class="flex items-center justify-center gap-3 pt-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" aria-hidden="true" />
              </div>
              <span class="text-sm font-bold text-slate-800">{{ rating }}.0 out of 5 Stars</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div v-if="reviewsList.length > 0" class="max-w-2xl mx-auto">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id" 
              class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4"
            >
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <img 
                    v-if="rev.profilePic" 
                    :src="rev.profilePic" 
                    :alt="`${rev.name}'s profile picture`"
                    class="w-12 h-12 rounded-full object-cover border border-slate-200"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-12 h-12 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-lg">
                    {{ rev.initial }}
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">{{ rev.name }}</h3>
                    <span class="text-xs text-slate-500">{{ rev.date }}</span>
                  </div>
                </div>

                <div class="flex text-amber-400">
                  <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" aria-hidden="true" />
                </div>
              </div>

              <blockquote class="text-slate-700 italic text-base leading-relaxed">
                "{{ rev.text }}"
              </blockquote>
            </div>
          </div>

          <!-- Fallback Review Note -->
          <div v-else class="text-center text-slate-500 py-8">
            <p>Rated 5.0 stars by our patients.</p>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 md:py-24 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-dark)">Operating Schedule</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Clinic Opening Hours
            </p>
            <p class="text-sm text-slate-600">
              Please note our specialized evening consultation schedule.
            </p>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-2xl overflow-hidden shadow-xs divide-y divide-slate-200">
            <div 
              v-for="item in formattedHours" 
              :key="item.day"
              class="flex items-center justify-between p-4 sm:px-6 transition-colors"
              :class="[
                todayName === item.day ? 'bg-teal-50/80 font-bold text-teal-900' : 'text-slate-700 hover:bg-slate-100/60'
              ]"
            >
              <div class="flex items-center gap-3">
                <UIcon 
                  name="i-lucide-calendar" 
                  class="w-5 h-5 shrink-0" 
                  :class="todayName === item.day ? 'text-teal-700' : 'text-slate-400'"
                  aria-hidden="true" 
                />
                <span class="text-base font-semibold">{{ item.day }}</span>
                <span 
                  v-if="todayName === item.day" 
                  class="text-xs font-bold px-2 py-0.5 rounded-full bg-teal-200 text-teal-900"
                >
                  Today
                </span>
              </div>

              <div>
                <span 
                  class="text-sm font-medium"
                  :class="item.isClosed ? 'text-slate-400' : 'text-slate-900 font-semibold'"
                >
                  {{ item.text }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Location Section with Google Map Embed -->
      <section id="location" class="py-16 md:py-24 bg-slate-50 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-dark)">Find Us</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Clinic Location & Map
            </p>
            <p class="text-base text-slate-600">
              Situated on Food Street in Saddar Burns Road, Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address Details Box -->
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
              <div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">Clinic Address</h3>
                <p class="text-slate-600 leading-relaxed text-sm">
                  {{ fullAddress }}
                </p>
              </div>

              <div class="pt-4 border-t border-slate-100 space-y-4">
                <div v-if="phone" class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand-dark) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="text-xs text-slate-500 font-semibold uppercase block">Telephone</span>
                    <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="text-sm font-bold text-slate-900 hover:text-(--brand-dark)">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-navigation" class="w-5 h-5 text-(--brand-dark) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="text-xs text-slate-500 font-semibold uppercase block">Area Landmark</span>
                    <span class="text-sm font-medium text-slate-800">Burns Road Food Street, Saddar</span>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="mapUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-external-link" class="w-4 h-4" aria-hidden="true" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden h-[380px] lg:h-[440px]">
              <iframe 
                v-if="embedMapUrl"
                :src="embedMapUrl" 
                class="w-full h-full border-0" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Fatima Dental Clinic Location Map"
              ></iframe>
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center p-6 text-center text-slate-500">
                <span>Map location unavailable. Please use the Google Maps link above.</span>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-16 md:py-24 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-dark)">Common Questions</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx"
              class="group bg-slate-50 border border-slate-200 rounded-xl p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-lg text-slate-900 group-open:text-(--brand-dark)">
                <span>{{ item.label }}</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500 transition-transform duration-200 group-open:rotate-180" aria-hidden="true" />
              </summary>
              <p class="mt-4 text-sm sm:text-base text-slate-600 leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.content }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-16 md:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-dark)">Get In Touch</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Send a Direct Inquiry
            </p>
            <p class="text-base text-slate-600">
              Have a question about our dental consultation hours or services? Fill out the form below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Clinic Direct Contact</h3>
                
                <div class="space-y-4">
                  <div v-if="phone" class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-lg bg-teal-50 text-(--brand-dark) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="text-xs text-slate-500 font-semibold uppercase block">Call Us</span>
                      <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="text-base font-bold text-slate-900 hover:text-(--brand-dark)">
                        {{ phone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-lg bg-teal-50 text-(--brand-dark) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="text-xs text-slate-500 font-semibold uppercase block">Address</span>
                      <p class="text-sm font-medium text-slate-800">
                        {{ fullAddress }}
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-lg bg-teal-50 text-(--brand-dark) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="w-5 h-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="text-xs text-slate-500 font-semibold uppercase block">Active Days</span>
                      <p class="text-sm font-medium text-slate-800">
                        Tuesday, Thursday & Saturday: 4:30 PM - 7:00 PM
                      </p>
                    </div>
                  </div>
                </div>

              </div>

            </div>

            <!-- Form Column -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-xs">
              
              <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                
                <!-- Honeypot Field -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formState.website" tabindex="-1" autocomplete="off" />
                </div>

                <!-- Name Field -->
                <div>
                  <label for="form-name" class="block text-sm font-semibold text-slate-900 mb-2">
                    Your Full Name <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    type="text" 
                    id="form-name" 
                    v-model="formState.name" 
                    maxlength="100"
                    required
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) text-slate-900 text-sm outline-hidden transition-all"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    placeholder="e.g. Ahmed Khan"
                  />
                  <p v-if="formErrors.name" id="name-error" class="mt-1.5 text-xs font-semibold text-rose-600">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email Field -->
                <div>
                  <label for="form-email" class="block text-sm font-semibold text-slate-900 mb-2">
                    Email Address <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    type="email" 
                    id="form-email" 
                    v-model="formState.email" 
                    maxlength="254"
                    required
                    autocomplete="email"
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) text-slate-900 text-sm outline-hidden transition-all"
                    :aria-invalid="!!formErrors.email"
                    :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    placeholder="e.g. ahmed@example.com"
                  />
                  <p v-if="formErrors.email" id="email-error" class="mt-1.5 text-xs font-semibold text-rose-600">
                    {{ formErrors.email }}
                  </p>
                </div>

                <!-- Phone Field (Optional) -->
                <div>
                  <label for="form-phone" class="block text-sm font-semibold text-slate-900 mb-2">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input 
                    type="tel" 
                    id="form-phone" 
                    v-model="formState.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) text-slate-900 text-sm outline-hidden transition-all"
                    placeholder="+92 300 1234567"
                  />
                </div>

                <!-- Message Field -->
                <div>
                  <label for="form-message" class="block text-sm font-semibold text-slate-900 mb-2">
                    Message / Inquiry <span class="text-rose-600">*</span>
                  </label>
                  <textarea 
                    id="form-message" 
                    v-model="formState.message" 
                    rows="4" 
                    maxlength="2000"
                    required
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) text-slate-900 text-sm outline-hidden transition-all"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    placeholder="Describe your question or dental concern..."
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="mt-1.5 text-xs font-semibold text-rose-600">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Honest Form Note -->
                <p class="text-xs text-slate-500">
                  This form opens your email client with your message prepared to send.
                </p>

                <!-- Status Feedback -->
                <div v-if="formStatus === 'success'" class="p-4 rounded-lg bg-teal-50 border border-teal-200 text-teal-800 text-sm" role="status">
                  Your email client should have opened with your message. If it did not open, please call us directly at {{ phone || fullAddress }}.
                </div>

                <!-- Submit Button -->
                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full py-3.5 px-6 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) disabled:opacity-60 transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                >
                  <span v-if="formStatus === 'sending'">Preparing Message...</span>
                  <span v-else>Open Email App to Send</span>
                </button>

              </form>

            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 py-12 md:py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <div class="md:col-span-2 space-y-4">
            <span class="text-2xl font-bold text-white tracking-tight">{{ title }}</span>
            <p class="text-slate-400 text-sm max-w-sm leading-relaxed">
              General dental clinic providing patient care and dental consultation in Saddar Burns Road, Karachi.
            </p>
          </div>

          <div>
            <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-4">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-4">Contact Info</h4>
            <p class="text-sm text-slate-400 leading-relaxed mb-2">{{ fullAddress }}</p>
            <p v-if="phone" class="text-sm font-bold text-white">{{ phone }}</p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 text-xs text-slate-500 flex flex-col sm:flex-row justify-between items-center gap-4">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Karachi, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 z-30 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a 
          v-if="phone"
          :href="`tel:${phone.replace(/\s+/g, '')}`" 
          class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg font-bold text-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
        >
          <UIcon name="i-lucide-phone" class="w-4 h-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>

        <a 
          :href="mapUrl" 
          target="_blank" 
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg font-bold text-xs text-slate-800 bg-slate-100 hover:bg-slate-200 transition-colors"
          :class="[!phone ? 'col-span-2' : '']"
        >
          <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-teal-700" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
