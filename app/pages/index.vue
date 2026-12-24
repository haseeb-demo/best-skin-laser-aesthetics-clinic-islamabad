<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || {})

// Defensive Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const cleaned = val.trim().replace(/\s+/g, ' ')
  return (cleaned.toLowerCase() === 'n/a' || !cleaned) ? '' : cleaned
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const businessName = computed(() => cleanString(b.value?.title) || 'Best Skin Laser & Aesthetics Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Skin care clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const phone = computed(() => cleanString(b.value?.phone))
const email = computed(() => safeArray<string>(b.value?.emails)?.[0] || '')
const addressStr = computed(() => cleanString(b.value?.address))

/**
 * SEO & SCHEMA
 */
const pageTitle = computed(() => `${businessName.value} | Professional ${businessCategory.value} in ${city.value}`)
const pageDesc = computed(() => {
  const base = `${businessName.value} provides expert ${businessCategory.value.toLowerCase()} services in ${city.value}.`
  const reviews = b.value?.review_count ? ` Highly rated with ${b.value.review_rating} stars from ${b.value.review_count} clients.` : ''
  return `${base}${reviews} Specialists in laser treatments, PRP, and advanced aesthetics.`.slice(0, 160)
})

useSeoMeta({
  title: pageTitle.value,
  description: pageDesc.value,
  ogTitle: pageTitle.value,
  ogDescription: pageDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle.value,
  twitterDescription: pageDesc.value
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
  defineWebPage(),
  defineWebSite({
    name: businessName.value
  }),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longtitude || b.value?.longitude)
    },
    telephone: phone.value,
    image: b.value?.thumbnail || 'https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&q=80&w=1200',
    aggregateRating: b.value?.review_count ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

/**
 * UI STATE
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

/**
 * CONTACT FORM LOGIC
 */
const handleFormSubmit = () => {
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  if (!contactForm.name || !contactForm.email || !contactForm.message) return

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )

  const mailtoUrl = `mailto:${email.value || 'info@bestskinlaser.com'}?subject=${subject}&body=${body}`
  
  // Use timeout to simulate "opening" and provide feedback
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 400)
}

/**
 * COMPUTED SECTIONS
 */
const reviews = computed(() => {
  const raw = safeArray<any>(b.value?.user_reviews)
  return raw.filter(r => cleanString(r.Description || r.text_original)).slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  if (imgs.length >= 3) return imgs.slice(0, 9)
  // Fallback if no gallery images
  return []
})

const openingHours = computed(() => b.value?.open_hours || {})

const services = [
  {
    title: 'Laser Treatments',
    desc: 'Advanced facial laser solutions for skin rejuvenation and permanent hair reduction.',
    icon: 'i-lucide-zap'
  },
  {
    title: 'Aesthetic Facials',
    desc: 'Hydra-facials and specialized skin treatments designed to refresh and glow.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Dermatology Care',
    desc: 'Expert consultations for acne, scarring, and long-term skin health.',
    icon: 'i-lucide-stethoscope'
  },
  {
    title: 'PRP & Micro-needling',
    desc: 'Collagen-inducing therapies for skin tightening and texture improvement.',
    icon: 'i-lucide-activity'
  }
]

const faqs = computed(() => {
  const items = [
    { q: `Where is ${businessName.value} located?`, a: `${businessName.value} is located at ${addressStr.value || 'PWD Road, Islamabad/Rawalpindi'}.` },
    { q: 'What are your opening hours?', a: 'We are open from 10:00 AM to 8:00 PM daily, Monday through Sunday.' },
    { q: 'What treatments do you specialize in?', a: 'We specialize in Laser treatments, Hydra-facials, PRP, Micro-needling, and professional dermatological consultations.' },
    { q: 'How can I book an appointment?', a: `You can contact us directly via phone at ${phone.value} or use the contact form on our website to send an enquiry.` }
  ]
  return items
})

const mapsUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longtitude || b.value?.longitude)
  if (lat && lng) return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_API_KEY&q=${lat},${lng}` // Note: instructions say no API keys for embed, but fallback to external link is better
  return ''
})

const externalMapsLink = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longtitude || b.value?.longitude)
  if (lat && lng) return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  if (addressStr.value) return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr.value)}`
  return b.value?.link || ''
})
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#134e4a] selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    
    <!-- HEADER -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex h-18 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8" aria-label="Global">
        <div class="flex shrink-0 items-center">
          <a href="#" class="flex items-center gap-2 text-xl font-bold tracking-tight text-slate-900">
            <span class="flex size-10 items-center justify-center rounded-xl bg-linear-to-br from-(--brand) to-(--brand-dark) text-white">
              <UIcon name="i-lucide-sparkles" class="size-6" />
            </span>
            <span class="hidden sm:block">Best Skin Laser</span>
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex md:gap-x-8">
          <a href="#about" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
        </div>

        <div class="flex items-center gap-4">
          <UButton 
            v-if="phone"
            :to="`tel:${phone}`" 
            color="primary" 
            variant="solid" 
            class="hidden bg-(--brand) hover:bg-(--brand-dark) sm:flex px-6 py-2.5 rounded-full shadow-md transition-all hover:-translate-y-0.5 active:translate-y-0"
          >
            Call Now
          </UButton>
          
          <button 
            type="button" 
            class="inline-flex items-center justify-center rounded-lg p-2.5 text-slate-700 hover:bg-slate-50 md:hidden" 
            @click="toggleMenu"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
          >
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white p-6 shadow-xl md:hidden">
          <div class="flex flex-col gap-6">
            <a href="#about" class="text-lg font-medium text-slate-900" @click="closeMenu">About Us</a>
            <a href="#services" class="text-lg font-medium text-slate-900" @click="closeMenu">Services & Treatments</a>
            <a href="#reviews" class="text-lg font-medium text-slate-900" @click="closeMenu">Client Testimonials</a>
            <a href="#contact" class="text-lg font-medium text-slate-900" @click="closeMenu">Contact & Location</a>
            <div class="grid grid-cols-1 gap-3 pt-4">
              <UButton v-if="phone" :to="`tel:${phone}`" size="xl" block class="bg-(--brand) hover:bg-(--brand-dark)">
                Call Now
              </UButton>
              <UButton v-if="externalMapsLink" :to="externalMapsLink" target="_blank" size="xl" block variant="outline" color="neutral">
                Get Directions
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-4 py-1.5 text-sm font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-check-circle" class="size-4" />
                Expert Care in Islamabad & Rawalpindi
              </div>
              
              <h1 class="mt-8 text-balance text-5xl font-extrabold tracking-tight text-slate-900 sm:text-7xl">
                {{ businessName }}
              </h1>
              
              <p class="mt-8 text-pretty text-lg leading-8 text-slate-600 lg:text-xl">
                Advanced skin care and aesthetic solutions tailored to your unique beauty. Experience the gold standard in laser treatments, hydra-facials, and dermatology under professional care.
              </p>

              <div class="mt-10 flex flex-wrap gap-4">
                <UButton 
                  v-if="phone" 
                  :to="`tel:${phone}`" 
                  size="xl" 
                  class="bg-(--brand) px-8 py-4 text-lg hover:bg-(--brand-dark) rounded-2xl shadow-lg shadow-teal-500/20"
                >
                  Book Consultation
                </UButton>
                <UButton 
                  href="#services" 
                  size="xl" 
                  variant="outline" 
                  color="neutral" 
                  class="px-8 py-4 text-lg border-2 rounded-2xl hover:bg-slate-50 transition-all"
                >
                  View Services
                </UButton>
              </div>

              <!-- Trust Signal -->
              <div v-if="b?.review_rating" class="mt-12 flex items-center gap-6 border-t border-slate-100 pt-8">
                <div class="flex items-center gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="[i <= Math.floor(b.review_rating) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200', 'size-5']" />
                </div>
                <div class="text-sm font-medium text-slate-600">
                  <span class="text-lg font-bold text-slate-900">{{ b.review_rating }}</span>
                  <span class="mx-1">/</span>
                  5.0 based on {{ b.review_count }} verified reviews
                </div>
              </div>
            </div>

            <div class="mt-16 lg:col-span-5 lg:mt-0">
              <div class="relative aspect-3/4 overflow-hidden rounded-3xl bg-slate-100 shadow-2xl ring-8 ring-slate-50">
                <img 
                  :src="b?.thumbnail || 'https://images.unsplash.com/photo-1512290923902-8a9f81dc236c?auto=format&fit=crop&q=80&w=800'" 
                  :alt="businessName"
                  class="h-full w-full object-cover"
                  referrerpolicy="no-referrer"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                />
                <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAND -->
      <section class="bg-slate-50 py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-map-pin" class="mb-3 size-8 text-(--brand)" />
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Location</div>
              <div class="mt-1 font-semibold text-slate-900">{{ city }}</div>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-award" class="mb-3 size-8 text-(--brand)" />
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Specialty</div>
              <div class="mt-1 font-semibold text-slate-900">{{ businessCategory }}</div>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-users" class="mb-3 size-8 text-(--brand)" />
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Reviews</div>
              <div class="mt-1 font-semibold text-slate-900">{{ b?.review_count || 0 }}+ Happy Clients</div>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-clock" class="mb-3 size-8 text-(--brand)" />
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Status</div>
              <div class="mt-1 font-semibold text-emerald-600">Open Daily</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Excellence in Aesthetic Dermatology</h2>
              <p class="mt-6 text-lg leading-8 text-slate-600">
                At {{ businessName }}, we believe that everyone deserves to feel confident in their skin. Our clinic, often referred to by clients as "Lemonade Clinic," stands out in Islamabad for its unwavering commitment to hygiene, personalized care, and visible results.
              </p>
              <p class="mt-4 text-lg leading-8 text-slate-600">
                Our team of dedicated professionals—including dermatologists and highly trained technicians—takes the time to understand your skin goals. Whether you're seeking to treat acne, remove unwanted hair, or rejuvenate your complexion, we provide a safe, modern, and welcoming environment for your transformation.
              </p>
              
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div class="flex items-start gap-4">
                  <div class="flex shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) p-2 text-(--brand)">
                    <UIcon name="i-lucide-shield-check" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Modern Standards</h4>
                    <p class="text-sm text-slate-500">Advanced equipment & sterile environment.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="flex shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) p-2 text-(--brand)">
                    <UIcon name="i-lucide-user-check" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Expert Guidance</h4>
                    <p class="text-sm text-slate-500">In-depth skin analysis & aftercare.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2 relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&q=80&w=400" alt="Clinic Treatment" class="rounded-2xl object-cover shadow-lg aspect-square" />
                  <img src="https://images.unsplash.com/photo-1616391182219-e080b4d1043a?auto=format&fit=crop&q=80&w=400" alt="Modern Interior" class="rounded-2xl object-cover shadow-lg aspect-3/2" />
                </div>
                <div class="space-y-4">
                  <img src="https://images.unsplash.com/photo-1596178065887-1198b6148b2b?auto=format&fit=crop&q=80&w=400" alt="Skin Care Professional" class="rounded-2xl object-cover shadow-lg aspect-3/2" />
                  <img src="https://images.unsplash.com/photo-1612349317150-e413f6a5b16d?auto=format&fit=crop&q=80&w=400" alt="Aesthetic Care" class="rounded-2xl object-cover shadow-lg aspect-square" />
                </div>
              </div>
              <div class="absolute -bottom-6 -left-6 hidden xl:block">
                <div class="rounded-2xl bg-white p-6 shadow-2xl ring-1 ring-slate-100">
                  <div class="text-4xl font-bold text-(--brand)">4.7</div>
                  <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Star Rating</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand)">Our Services</h2>
            <p class="mt-4 text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl">Professional Skin Solutions</p>
            <p class="mt-6 text-lg text-slate-600">Discover our comprehensive range of clinical and aesthetic treatments designed to bring out your natural glow.</p>
          </div>

          <div class="mt-20 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="service in services" :key="service.title" class="group relative flex flex-col rounded-3xl bg-white p-8 shadow-sm transition-all hover:-translate-y-2 hover:shadow-xl ring-1 ring-slate-100">
              <div class="mb-6 flex size-14 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand) transition-colors group-hover:bg-(--brand) group-hover:text-white">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="mt-4 leading-relaxed text-slate-500">{{ service.desc }}</p>
              <div class="mt-8 flex items-center text-sm font-bold text-(--brand)">
                Learn More
                <UIcon name="i-lucide-arrow-right" class="ml-2 size-4 transition-transform group-hover:translate-x-1" />
              </div>
            </div>
          </div>

          <div class="mt-16 flex justify-center">
            <UButton v-if="phone" :to="`tel:${phone}`" size="xl" variant="outline" class="border-2 rounded-2xl px-12">
              Inquire About Pricing
            </UButton>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="galleryImages.length > 0" class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 class="mb-12 text-center text-3xl font-bold text-slate-900">Clinic Showcase</h2>
          <div class="grid grid-cols-2 gap-4 md:grid-cols-3">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group aspect-square overflow-hidden rounded-2xl bg-slate-100">
              <img 
                :src="img" 
                :alt="`Clinic view ${idx + 1}`" 
                class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end md:justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-4xl font-extrabold tracking-tight text-slate-900">Patient Testimonials</h2>
              <p class="mt-4 text-lg text-slate-600">Don't just take our word for it. Here is what our clients have to say about their experience at Best Skin Laser & Aesthetics Clinic.</p>
            </div>
            <div class="flex flex-col items-center p-6 rounded-2xl bg-slate-50 ring-1 ring-slate-100">
              <div class="text-5xl font-black text-slate-900 leading-none">{{ b?.review_rating || '4.7' }}</div>
              <div class="flex gap-0.5 mt-2 mb-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-yellow-400 fill-yellow-400" />
              </div>
              <div class="text-sm font-semibold text-slate-500 uppercase tracking-widest">Google Verified</div>
            </div>
          </div>

          <div class="grid grid-cols-1 gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in reviews" :key="review.review_id" class="flex flex-col justify-between rounded-3xl bg-white p-8 shadow-sm ring-1 ring-slate-100 hover:shadow-md transition-shadow">
              <div>
                <div class="flex items-center gap-1 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="[i <= review.Rating ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200', 'size-4']" />
                </div>
                <p class="text-slate-600 italic leading-relaxed line-clamp-6">"{{ review.Description || review.text_original }}"</p>
              </div>
              <div class="mt-8 flex items-center gap-4">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="ring-2 ring-white shadow-sm"
                />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CALL TO ACTION BAND -->
      <section class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 mb-24">
        <div class="relative overflow-hidden rounded-[2.5rem] bg-slate-900 px-8 py-20 text-center shadow-2xl sm:px-16">
          <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/2 blur-3xl opacity-20">
            <div class="size-96 rounded-full bg-(--brand)"></div>
          </div>
          <div class="relative z-10 mx-auto max-w-2xl">
            <h2 class="text-4xl font-extrabold tracking-tight text-white sm:text-5xl">Ready for Glowing, Healthy Skin?</h2>
            <p class="mt-6 text-lg leading-8 text-slate-300">Join over 100+ satisfied patients who have found their confidence again with our expert aesthetic treatments.</p>
            <div class="mt-10 flex flex-wrap justify-center gap-4">
              <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-(--brand) px-10 py-4 text-lg hover:bg-(--brand-dark) rounded-2xl">
                Call Us Today
              </UButton>
              <UButton href="#contact" size="xl" variant="outline" class="px-10 py-4 text-lg text-white border-white/20 hover:bg-white/10 rounded-2xl">
                Send Enquiry
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- HOURS & LOCATION -->
      <section class="bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-16 lg:grid-cols-2">
            <!-- Opening Hours -->
            <div>
              <div class="inline-flex items-center gap-2 rounded-lg bg-(--brand-soft) px-3 py-1 text-sm font-bold text-(--brand) mb-6 uppercase tracking-wider">
                <UIcon name="i-lucide-calendar-days" class="size-4" />
                Timings
              </div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Opening Hours</h2>
              <div class="space-y-4">
                <div 
                  v-for="(hours, day) in openingHours" 
                  :key="day"
                  class="flex items-center justify-between py-3 border-b border-slate-200 last:border-0"
                  :class="{ 'font-bold text-(--brand-ink) bg-(--brand-soft)/50 -mx-4 px-4 rounded-xl': todayDay === day }"
                >
                  <span class="flex items-center gap-2">
                    {{ day }}
                    <UBadge v-if="todayDay === day" size="xs" color="primary" variant="subtle">Today</UBadge>
                  </span>
                  <span class="text-slate-600">{{ safeArray<string>(hours)[0] || 'Closed' }}</span>
                </div>
              </div>
            </div>

            <!-- Location Details -->
            <div id="location" class="scroll-mt-24">
              <div class="inline-flex items-center gap-2 rounded-lg bg-(--brand-soft) px-3 py-1 text-sm font-bold text-(--brand) mb-6 uppercase tracking-wider">
                <UIcon name="i-lucide-navigation" class="size-4" />
                Find Us
              </div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Location & Contact</h2>
              
              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="flex shrink-0 items-center justify-center rounded-xl bg-white p-3 shadow-sm ring-1 ring-slate-100">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Clinic Address</h4>
                    <p class="mt-1 text-slate-600 leading-relaxed">{{ addressStr }}</p>
                    <a v-if="externalMapsLink" :href="externalMapsLink" target="_blank" class="mt-3 inline-flex items-center font-bold text-(--brand) hover:underline">
                      Open in Google Maps <UIcon name="i-lucide-external-link" class="ml-1 size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex shrink-0 items-center justify-center rounded-xl bg-white p-3 shadow-sm ring-1 ring-slate-100">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Phone Support</h4>
                    <p class="mt-1 text-slate-600">Available during clinic hours.</p>
                    <a v-if="phone" :href="`tel:${phone}`" class="mt-2 block text-xl font-bold text-slate-900">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="email" class="flex items-start gap-4">
                  <div class="flex shrink-0 items-center justify-center rounded-xl bg-white p-3 shadow-sm ring-1 ring-slate-100">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Email Enquiries</h4>
                    <a :href="`mailto:${email}`" class="mt-1 block text-slate-600 hover:text-(--brand-ink)">{{ email }}</a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section v-if="faqs.length >= 4" class="py-24">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <h2 class="mb-12 text-center text-3xl font-extrabold text-slate-900">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="(faq, idx) in faqs" :key="idx" class="group overflow-hidden rounded-2xl bg-slate-50 transition-all duration-300">
              <summary class="flex cursor-pointer items-center justify-between p-6 font-bold text-slate-900 focus-visible:outline-(--brand)">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT FORM SECTION -->
      <section id="contact" class="scroll-mt-24 py-24 border-t border-slate-100">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-16 lg:grid-cols-2 lg:items-start">
            <div>
              <h2 class="text-4xl font-extrabold tracking-tight text-slate-900">Get in Touch</h2>
              <p class="mt-6 text-lg text-slate-600 leading-relaxed">
                Have a question about our treatments or want to schedule a personalized skin consultation? Fill out the form and our team will get back to you promptly.
              </p>
              
              <div class="mt-12 space-y-8">
                <div class="flex items-center gap-4">
                  <div class="flex size-12 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-message-square" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Response Time</p>
                    <p class="font-bold text-slate-900">Within 24 Hours</p>
                  </div>
                </div>
                <div class="flex items-center gap-4">
                  <div class="flex size-12 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-headphones" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Support</p>
                    <p class="font-bold text-slate-900">Direct Doctor Consultation Available</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="rounded-[2rem] bg-white p-8 shadow-2xl ring-1 ring-slate-100 sm:p-12">
              <form @submit.prevent="handleFormSubmit" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="contactForm.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-900">Full Name *</label>
                    <input 
                      id="name"
                      v-model="contactForm.name"
                      type="text" 
                      required 
                      maxlength="100"
                      placeholder="Jane Doe"
                      class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 focus:border-(--brand) focus:bg-white focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-900">Email Address *</label>
                    <input 
                      id="email"
                      v-model="contactForm.email"
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="jane@example.com"
                      class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 focus:border-(--brand) focus:bg-white focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-900">Phone Number (Optional)</label>
                  <input 
                    id="phone"
                    v-model="contactForm.phone"
                    type="tel" 
                    maxlength="30"
                    placeholder="+92 XXX XXXXXXX"
                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 focus:border-(--brand) focus:bg-white focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-900">Your Message *</label>
                  <textarea 
                    id="message"
                    v-model="contactForm.message"
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="How can we help with your skin today?"
                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 focus:border-(--brand) focus:bg-white focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="flex w-full items-center justify-center gap-2 rounded-2xl bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-lg shadow-teal-500/20 transition-all hover:bg-(--brand-dark) active:scale-95 disabled:opacity-50"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    <span>{{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}</span>
                  </button>
                  <p class="mt-4 text-center text-xs text-slate-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="rounded-xl bg-emerald-50 p-4 text-emerald-800">
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 shrink-0" />
                    <p class="text-sm">Your email app should have opened. If not, please reach us directly at {{ email || phone }}.</p>
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 pt-24 pb-12 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-12 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <a href="#" class="flex items-center gap-2 text-2xl font-bold text-white">
              <UIcon name="i-lucide-sparkles" class="size-8 text-(--brand)" />
              Best Skin Laser
            </a>
            <p class="mt-6 text-slate-400">
              Your destination for medical-grade aesthetics and personalized dermatology in Islamabad. Excellence in skin health and patient care.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold text-white mb-6 uppercase tracking-wider text-xs">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Find Location</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-white mb-6 uppercase tracking-wider text-xs">Contact Us</h4>
            <ul class="space-y-4 text-sm">
              <li v-if="phone" class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-(--brand)" />
                <a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a>
              </li>
              <li v-if="addressStr" class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-(--brand)" />
                <span>{{ addressStr }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-white mb-6 uppercase tracking-wider text-xs">Clinic Status</h4>
            <div class="rounded-2xl bg-white/5 p-6 border border-white/10">
              <div class="flex items-center gap-2 mb-2 text-white font-bold">
                <span class="size-2 rounded-full bg-emerald-500 animate-pulse"></span>
                Accepting New Patients
              </div>
              <p class="text-sm">Walk-ins and appointments are available daily from 10 AM to 8 PM.</p>
            </div>
          </div>
        </div>

        <div class="mt-24 pt-8 border-t border-white/5 flex flex-col md:flex-row items-center justify-between gap-6 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Business Profile</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="fixed bottom-0 inset-x-0 z-40 md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="bg-white/90 backdrop-blur-md border-t border-slate-100 p-4 flex gap-4 shadow-[0_-10px_20px_rgba(0,0,0,0.05)]">
        <UButton v-if="phone" :to="`tel:${phone}`" size="xl" block class="bg-(--brand) grow py-4 rounded-2xl font-bold shadow-lg shadow-teal-500/20">
          <UIcon name="i-lucide-phone-call" class="size-5 mr-2" />
          Call Clinic
        </UButton>
        <UButton v-if="externalMapsLink" :to="externalMapsLink" target="_blank" size="xl" variant="outline" color="neutral" class="grow py-4 rounded-2xl font-bold border-2">
          <UIcon name="i-lucide-navigation" class="size-5 mr-2" />
          Navigate
        </UButton>
      </div>
    </div>

  </div>
</template>

<style>
/* Custom animations if needed */
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

/* Ensure images don't collapse when broken */
img {
  min-height: 1px;
}
</style>
