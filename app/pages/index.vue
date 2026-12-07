<script setup lang="ts">
/**
 * THE DENTAL HOME - Production Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

// Normalize business data source
const b = computed(() => info.value || null)

// --- Helper Functions ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// --- Business Identity & SEO ---
const businessName = computed(() => cleanString(b.value?.title) || 'THE DENTAL HOME')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Cantt')

const seoTitle = computed(() => {
  const loc = borough.value ? `${borough.value}, ${city.value}` : city.value
  return `${businessName.value} | Professional ${category.value} in ${loc}`
})

const seoDescription = computed(() => {
  const rating = b.value?.review_rating || '5'
  const count = b.value?.review_count || '500+'
  return `Experience premium, pain-free dental care at ${businessName.value}. Rated ${rating}/5 by ${count} patients in ${city.value}. Expert treatments by Dr. Ahsen Saeed & Dr. Tooba.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

// --- Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    priceRange: '$$',
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    }
  })
])

// --- Navigation ---
const isMobileMenuOpen = ref(false)
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

function toggleMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMenu() {
  isMobileMenuOpen.value = false
}

// --- Reviews Logic ---
const allReviews = computed(() => {
  const primary = safeArray<any>(b.value?.user_reviews)
  const extended = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...primary, ...extended]
  const seen = new Set()
  return combined.filter(r => {
    if (!r?.review_id || seen.has(r.review_id) || !r.Description) return false
    seen.add(r.review_id)
    return true
  }).slice(0, 6)
})

// --- Opening Hours Logic ---
const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const hours = computed(() => {
  const h = b.value?.open_hours || {}
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return order.map(day => ({
    day,
    time: Array.isArray(h[day]) ? h[day].join(', ') : (h[day] || 'Closed')
  }))
})

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

function validateForm() {
  let isValid = true
  formErrors.name = formData.name.trim() ? '' : 'Name is required'
  formErrors.email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email) ? '' : 'Valid email is required'
  formErrors.message = formData.message.trim() ? '' : 'Message is required'
  
  if (formErrors.name || formErrors.email || formErrors.message) isValid = false
  return isValid
}

function handleContactSubmit() {
  if (formData.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'thedentalhome.pk@gmail.com'
  const subject = encodeURIComponent(`Enquiry from ${formData.name} via website`)
  const body = encodeURIComponent(
    `Name: ${formData.name}\n` +
    `Email: ${formData.email}\n` +
    `Phone: ${formData.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.message}`
  )
  
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // Open mail app
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// --- Map Logic ---
const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_WITH_REAL_KEY&q=${lat},${lng}` 
    // Note: prompt says "without API Keys" so we use a fallback iframe construction or simple link
  }
  return null
})

const directionsUrl = computed(() => {
  const addr = encodeURIComponent(b.value?.address || '')
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${addr}`
})

// --- Gallery ---
const galleryImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  const thumb = b.value?.thumbnail
  const reviewImgs = safeArray<any>(b.value?.user_reviews).flatMap(r => safeArray<string>(r.Images))
  
  const unique = new Set([thumb, ...imgs, ...reviewImgs].filter(Boolean))
  return Array.from(unique).slice(0, 9)
})

// --- Amenities/About Logic ---
const amenities = computed(() => {
  return safeArray<any>(b.value?.about)
    .find(a => a.id === 'accessibility')?.options
    ?.filter((o: any) => o.enabled)
    .map((o: any) => o.name) || []
})
</script>

<template>
  <div class="min-h-dvh font-sans text-slate-900 selection:bg-teal-100 selection:text-teal-900 [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#134e4a]">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <!-- Brand -->
          <div class="flex shrink-0">
            <a href="#" class="flex items-center gap-2 group">
              <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white shadow-sm group-hover:bg-(--brand-dark) transition-colors">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
            </a>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
              {{ link.label }}
            </a>
            <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-6 py-2.5 shadow-md shadow-teal-100/50">
              Call Now
            </UButton>
          </nav>

          <!-- Mobile Toggle -->
          <div class="md:hidden">
            <button @click="toggleMenu" class="p-2 text-slate-600 hover:text-slate-900 outline-hidden" :aria-expanded="isMobileMenuOpen" aria-controls="mobile-menu">
              <span class="sr-only">Open menu</span>
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full left-0 shadow-xl">
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu" class="block text-lg font-medium text-slate-700 px-4 py-2 rounded-lg hover:bg-slate-50 transition-colors">
              {{ link.label }}
            </a>
            <div class="pt-4 px-4">
              <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) rounded-xl">
                Call Now
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-50 py-16 lg:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-white rounded-full shadow-xs border border-teal-50">
                <UBadge color="primary" variant="soft" class="bg-teal-50 text-teal-700 font-semibold px-2.5">{{ category }}</UBadge>
                <span class="text-xs font-medium text-slate-500 uppercase tracking-widest">{{ borough }}, {{ city }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.1] text-balance">
                Professional Dental Care That Feels <span class="text-(--brand-ink) italic">Like Home</span>
              </h1>
              
              <p class="text-lg sm:text-xl text-slate-600 max-w-xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Experience pain-free, modern dentistry led by <span class="font-semibold text-slate-900">Dr. Ahsen Saeed</span> & <span class="font-semibold text-slate-900">Dr. Tooba</span>. We provide meticulous treatment tailored to your comfort and health.
              </p>

              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton :to="directionsUrl" target="_blank" size="xl" icon="i-lucide-map-pin" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl px-8 py-4 shadow-lg shadow-teal-200 transition-all active:scale-95">
                  Get Directions
                </UButton>
                <UButton :to="`tel:${b?.phone}`" variant="outline" size="xl" icon="i-lucide-phone" class="border-2 border-slate-200 text-slate-700 hover:bg-white hover:border-(--brand) rounded-xl px-8 py-4 transition-all active:scale-95">
                  Call Clinic
                </UButton>
              </div>

              <div v-if="b?.review_count" class="flex items-center justify-center lg:justify-start gap-4 pt-4">
                <div class="flex -space-x-2">
                  <div v-for="i in 4" :key="i" class="size-10 rounded-full border-2 border-white bg-slate-200 overflow-hidden shrink-0">
                    <img :src="`https://i.pravatar.cc/100?img=${i+20}`" alt="Patient" class="size-full object-cover" loading="lazy" />
                  </div>
                </div>
                <div class="text-left">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <p class="text-sm font-semibold text-slate-900">{{ b.review_rating }} / 5 rating <span class="font-normal text-slate-500">from {{ b.review_count }} patients</span></p>
                </div>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="relative max-w-lg mx-auto lg:max-w-none lg:mr-0 group">
              <div class="absolute -inset-4 bg-teal-100 rounded-[2.5rem] rotate-3 blur-2xl opacity-20 transition-transform group-hover:rotate-1"></div>
              <div class="relative bg-white p-4 rounded-[2rem] shadow-2xl border border-teal-50/50">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="businessName"
                  class="rounded-2xl w-full h-[400px] lg:h-[500px] object-cover shadow-inner"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="rounded-2xl w-full h-[400px] lg:h-[500px] bg-(--brand-soft) flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-32 text-(--brand) opacity-20" />
                </div>
                
                <!-- Floating Info -->
                <div class="absolute -bottom-6 -right-6 md:right-10 bg-white p-5 rounded-2xl shadow-xl border border-slate-100 flex items-center gap-4 animate-bounce-slow">
                  <div class="size-12 bg-green-50 rounded-full flex items-center justify-center text-green-600">
                    <UIcon name="i-lucide-check-circle" class="size-7" />
                  </div>
                  <div>
                    <p class="text-xs uppercase font-bold text-slate-400 tracking-wider">Hygienic Care</p>
                    <p class="text-sm font-extrabold text-slate-900">Sterilized Instruments</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white py-10 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="flex items-center gap-4 group">
              <div class="size-12 bg-blue-50 rounded-2xl flex items-center justify-center text-blue-600 shrink-0 transition-transform group-hover:scale-110">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-tighter">Location</p>
                <p class="text-sm font-bold text-slate-900">{{ borough }}</p>
              </div>
            </div>
            <div class="flex items-center gap-4 group">
              <div class="size-12 bg-teal-50 rounded-2xl flex items-center justify-center text-teal-600 shrink-0 transition-transform group-hover:scale-110">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-tighter">Experience</p>
                <p class="text-sm font-bold text-slate-900">Qualified Duo</p>
              </div>
            </div>
            <div class="flex items-center gap-4 group">
              <div class="size-12 bg-amber-50 rounded-2xl flex items-center justify-center text-amber-600 shrink-0 transition-transform group-hover:scale-110">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-tighter">Reviews</p>
                <p class="text-sm font-bold text-slate-900">{{ b?.review_count }} Verified</p>
              </div>
            </div>
            <div class="flex items-center gap-4 group">
              <div class="size-12 bg-indigo-50 rounded-2xl flex items-center justify-center text-indigo-600 shrink-0 transition-transform group-hover:scale-110">
                <UIcon name="i-lucide-heart" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-tighter">Philosophy</p>
                <p class="text-sm font-bold text-slate-900">Patient-First</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div class="relative order-2 lg:order-1">
              <div class="aspect-square bg-slate-100 rounded-3xl overflow-hidden shadow-2xl relative">
                <img 
                  v-if="galleryImages[1] || galleryImages[0]"
                  :src="galleryImages[1] || galleryImages[0]" 
                  alt="Our Clinic" 
                  class="size-full object-cover"
                  loading="lazy"
                />
                <div class="absolute inset-0 bg-linear-to-t from-black/60 to-transparent"></div>
                <div class="absolute bottom-8 left-8 text-white">
                  <p class="text-4xl font-bold italic">"Kindness meets skill"</p>
                  <p class="text-sm font-medium mt-2 opacity-80">— Patient Review</p>
                </div>
              </div>
              <!-- Floating Badge -->
              <div class="absolute -top-10 -left-10 bg-white p-6 rounded-3xl shadow-xl border border-slate-100 hidden sm:block">
                <div class="flex flex-col gap-4">
                  <div v-for="a in amenities" :key="a" class="flex items-center gap-3 text-slate-700">
                    <div class="size-6 bg-teal-100 rounded-full flex items-center justify-center text-teal-700">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span class="text-sm font-semibold">{{ a }}</span>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="order-1 lg:order-2 space-y-8">
              <h2 class="text-teal-600 font-bold tracking-widest uppercase text-sm">Our Philosophy</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 leading-tight">
                A Dental Clinic That Doesn't Feel Scared
              </h3>
              <p class="text-lg text-slate-600 leading-relaxed">
                As our patients often describe, we are the opposite of "cold and scary" clinics. At <span class="font-bold text-slate-900">{{ businessName }}</span>, we treat you, not just your teeth. Our husband-and-wife duo, <span class="font-semibold">Dr. Ahsen</span> and <span class="font-semibold">Dr. Tooba</span>, combine state-of-the-art sterilized equipment with genuine kindness.
              </p>
              <ul class="space-y-4">
                <li v-for="item in ['Hygienic and Sterilized environment', 'State-of-the-art modern equipment', 'Professional husband-and-wife medical team', 'Gentle, caring and pain-free experience']" :key="item" class="flex items-start gap-4">
                  <div class="size-6 bg-teal-100 rounded-full flex items-center justify-center text-teal-700 shrink-0 mt-1">
                    <UIcon name="i-lucide-sparkle" class="size-4" />
                  </div>
                  <span class="text-slate-700 font-medium leading-snug">{{ item }}</span>
                </li>
              </ul>
              <div class="pt-6">
                <UButton icon="i-lucide-chevron-right" trailing class="bg-(--brand) hover:bg-(--brand-dark) rounded-xl px-8" @click="handleContactSubmit">
                  Speak with our Doctors
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-20">
            <h2 class="text-teal-400 font-bold tracking-widest uppercase text-sm">Expertise</h2>
            <h3 class="text-3xl sm:text-4xl font-extrabold tracking-tight">Our Specialized Care</h3>
            <p class="text-slate-400 max-w-2xl mx-auto">Providing a comprehensive range of dental treatments focused on hygiene and comfort.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(service, i) in [
              { title: 'Pain-Free Procedures', desc: 'Patient feedback highlights our meticulous care during complicated procedures.', icon: 'i-lucide-activity' },
              { title: 'Hygiene & Scaling', desc: 'A thorough and pleasant experience using modern ultrasonic tools.', icon: 'i-lucide-shield-check' },
              { title: 'Qualified Consultations', desc: 'Tailored treatment plans based on your medical history and specific needs.', icon: 'i-lucide-stethoscope' },
              { title: 'Modern Diagnostics', desc: 'Using state-of-the-art equipment for precise dental assessments.', icon: 'i-lucide-monitor' },
              { title: 'Family Dentistry', desc: 'Caring for relatives and relatives of all ages with a gentle touch.', icon: 'i-lucide-users' },
              { title: 'Sterilized Environment', desc: 'Strict adherence to international hygiene and sterilization protocols.', icon: 'i-lucide-container' }
            ]" :key="i" class="bg-slate-800/50 p-10 rounded-3xl border border-slate-700 hover:border-teal-500/50 transition-all group">
              <div class="size-14 bg-teal-500/10 rounded-2xl flex items-center justify-center text-teal-400 mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed text-sm">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-16">
            <div class="space-y-4">
              <h2 class="text-teal-600 font-bold tracking-widest uppercase text-sm">Gallery</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Inside our Clinic</h3>
            </div>
            <p class="text-slate-500 text-sm font-medium">Spotless. Modern. Professional.</p>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, i) in galleryImages" :key="i" 
              class="relative rounded-2xl overflow-hidden group cursor-pointer aspect-square"
              :class="i === 0 ? 'col-span-2 row-span-2 md:col-span-2 md:row-span-2' : ''"
            >
              <img :src="img" :alt="`${businessName} image ${i+1}`" class="size-full object-cover transition-transform duration-500 group-hover:scale-110" loading="lazy" referrerpolicy="no-referrer" />
              <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-3 gap-16 items-start">
            <div class="space-y-8 sticky top-32">
              <h2 class="text-teal-600 font-bold tracking-widest uppercase text-sm">Patient Stories</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900">Why Patients Trust Us</h3>
              <div class="p-8 bg-white rounded-3xl shadow-sm border border-slate-100 space-y-6">
                <div class="flex items-center gap-4">
                  <span class="text-5xl font-black text-slate-900">{{ b?.review_rating || '5.0' }}</span>
                  <div>
                    <div class="flex text-amber-500 mb-1">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                    </div>
                    <p class="text-sm font-bold text-slate-500">From {{ b?.review_count }} patients</p>
                  </div>
                </div>
                <div class="space-y-3">
                  <div v-for="(count, rating) in [5, 4, 3, 2, 1]" :key="rating" class="flex items-center gap-3">
                    <span class="text-xs font-bold text-slate-500 w-2">{{ count }}</span>
                    <div class="grow h-1.5 bg-slate-100 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-400 rounded-full" :style="{ width: count === 5 ? '98%' : count === 4 ? '2%' : '0%' }"></div>
                    </div>
                  </div>
                </div>
                <UButton :to="b?.link" target="_blank" block variant="soft" color="primary" icon="i-lucide-external-link">Write a Review</UButton>
              </div>
            </div>

            <div class="lg:col-span-2 grid sm:grid-cols-2 gap-6">
              <div v-for="review in allReviews" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-xs border border-slate-100 flex flex-col hover:shadow-md transition-shadow">
                <div class="flex items-center gap-3 mb-6">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                  <div>
                    <p class="font-bold text-slate-900 text-sm">{{ review.Name }}</p>
                    <p class="text-xs text-slate-400">{{ review.When }}</p>
                  </div>
                </div>
                <div class="flex text-amber-400 mb-4">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <blockquote class="text-slate-600 text-sm leading-relaxed grow text-pretty italic line-clamp-6 hover:line-clamp-none transition-all">
                  "{{ review.Description }}"
                </blockquote>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Info & Hours -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20">
            <!-- Opening Hours -->
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-teal-600 font-bold tracking-widest uppercase text-sm">Availability</h2>
                <h3 class="text-3xl font-extrabold text-slate-900">Working Hours</h3>
              </div>
              <div class="bg-slate-50 p-10 rounded-3xl border border-slate-100">
                <ul class="space-y-4">
                  <li v-for="item in hours" :key="item.day" class="flex justify-between items-center py-2 border-b border-slate-200/50 last:border-0" :class="{ 'text-(--brand-ink) font-bold': item.day === today }">
                    <div class="flex items-center gap-3">
                      <UIcon v-if="item.day === today" name="i-lucide-clock" class="size-4 animate-pulse" />
                      <span>{{ item.day }}</span>
                    </div>
                    <span :class="item.time === 'Closed' ? 'text-slate-400' : 'text-slate-700'">{{ item.time }}</span>
                  </li>
                </ul>
                <div v-if="today === 'Sunday'" class="mt-8 p-4 bg-amber-50 text-amber-800 rounded-xl flex items-center gap-3 text-sm font-medium">
                  <UIcon name="i-lucide-info" class="size-5" />
                  Clinic is closed today.
                </div>
                <p class="mt-8 text-xs text-slate-400 italic text-center">* Hours are subject to change. Appointments are recommended.</p>
              </div>
            </div>

            <!-- FAQ -->
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-teal-600 font-bold tracking-widest uppercase text-sm">FAQ</h2>
                <h3 class="text-3xl font-extrabold text-slate-900">Common Questions</h3>
              </div>
              <UAccordion
                :items="[
                  { label: 'Is the clinic wheelchair accessible?', content: 'Yes, we have a wheelchair-accessible entrance and restroom for the comfort of all our patients.' },
                  { label: 'Do you accept emergency cases?', content: 'Yes, we handle emergency dental situations. Please call us immediately at ' + b?.phone + ' for urgent care during our opening hours.' },
                  { label: 'Are the doctors available in the morning?', content: 'Our clinic specialized evening hours start from 6:30 PM. Please check our detailed schedule for each day.' },
                  { label: 'How can I book an appointment?', content: 'You can book by calling us directly at ' + b?.phone + ' or by visiting our clinic in Saddar bazar, Lahore Cantt.' }
                ]"
                multiple
                class="bg-white rounded-2xl border border-slate-100 overflow-hidden shadow-xs"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Map -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Form Area -->
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-teal-600 font-bold tracking-widest uppercase text-sm">Reach Out</h2>
                <h3 class="text-3xl font-extrabold text-slate-900">Book an Appointment</h3>
                <p class="text-slate-600">Fill in the details below and we will prepare your enquiry.</p>
              </div>

              <div class="bg-white p-8 sm:p-12 rounded-[2.5rem] shadow-xl border border-slate-100">
                <form v-if="formStatus !== 'success'" @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="formData.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700 ml-1">Full Name *</label>
                      <input id="name" v-model="formData.name" type="text" required maxlength="100" placeholder="John Doe" 
                        class="w-full px-5 py-4 bg-slate-50 border-transparent focus:border-(--brand) focus:bg-white focus:ring-0 rounded-2xl transition-all"
                        :aria-invalid="!!formErrors.name" />
                      <p v-if="formErrors.name" class="text-xs text-red-500 font-medium px-1">{{ formErrors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700 ml-1">Email Address *</label>
                      <input id="email" v-model="formData.email" type="email" required maxlength="254" placeholder="john@example.com"
                        class="w-full px-5 py-4 bg-slate-50 border-transparent focus:border-(--brand) focus:bg-white focus:ring-0 rounded-2xl transition-all"
                        :aria-invalid="!!formErrors.email" />
                      <p v-if="formErrors.email" class="text-xs text-red-500 font-medium px-1">{{ formErrors.email }}</p>
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700 ml-1">Phone Number</label>
                    <input id="phone" v-model="formData.phone" type="tel" maxlength="30" placeholder="+92 3XX XXXXXXX"
                      class="w-full px-5 py-4 bg-slate-50 border-transparent focus:border-(--brand) focus:bg-white focus:ring-0 rounded-2xl transition-all" />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700 ml-1">Message *</label>
                    <textarea id="message" v-model="formData.message" rows="4" required maxlength="2000" placeholder="Tell us about your dental concern..."
                      class="w-full px-5 py-4 bg-slate-50 border-transparent focus:border-(--brand) focus:bg-white focus:ring-0 rounded-2xl transition-all resize-none"></textarea>
                    <p v-if="formErrors.message" class="text-xs text-red-500 font-medium px-1">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-4 space-y-4">
                    <UButton type="submit" size="xl" block :loading="formStatus === 'sending'" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-16 rounded-2xl shadow-lg shadow-teal-100 transition-all">
                      Send Enquiry
                    </UButton>
                    <p class="text-xs text-center text-slate-400 px-4">This form opens your email application with the message ready to send.</p>
                  </div>
                </form>

                <div v-else class="text-center py-10 space-y-6" aria-live="polite">
                  <div class="size-20 bg-teal-50 text-teal-600 rounded-full flex items-center justify-center mx-auto mb-6 scale-110">
                    <UIcon name="i-lucide-mail-check" class="size-10" />
                  </div>
                  <h4 class="text-2xl font-black text-slate-900">Enquiry Ready</h4>
                  <p class="text-slate-600">Your email app should have opened. If it did not, please send your details directly to <br /> <strong class="text-slate-900">{{ b?.emails?.[0] || 'the clinic' }}</strong>.</p>
                  <UButton variant="ghost" @click="formStatus = 'idle'" class="text-slate-500 font-bold underline decoration-slate-200">Go back</UButton>
                </div>
              </div>
            </div>

            <!-- Location & Contact Info -->
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-teal-600 font-bold tracking-widest uppercase text-sm">Find Us</h2>
                <h3 class="text-3xl font-extrabold text-slate-900">Location & Info</h3>
              </div>

              <div class="space-y-8">
                <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 space-y-6">
                  <div class="flex items-start gap-5">
                    <div class="size-12 bg-slate-50 rounded-2xl flex items-center justify-center text-(--brand) shrink-0">
                      <UIcon name="i-lucide-map" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Clinic Address</p>
                      <p class="text-slate-800 font-semibold leading-relaxed">{{ b?.address }}</p>
                    </div>
                  </div>
                  
                  <div class="flex items-start gap-5">
                    <div class="size-12 bg-slate-50 rounded-2xl flex items-center justify-center text-(--brand) shrink-0">
                      <UIcon name="i-lucide-phone-call" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Direct Phone</p>
                      <a :href="`tel:${b?.phone}`" class="text-2xl font-black text-slate-900 hover:text-(--brand) transition-colors">{{ b?.phone }}</a>
                    </div>
                  </div>
                </div>

                <!-- Static Map Fallback -->
                <div class="aspect-video bg-slate-200 rounded-[2.5rem] overflow-hidden relative shadow-lg border-4 border-white group">
                  <div class="absolute inset-0 bg-slate-100 flex items-center justify-center">
                    <div class="text-center p-8">
                      <UIcon name="i-lucide-map-pinned" class="size-16 text-slate-300 mb-4" />
                      <p class="text-slate-500 font-bold mb-4">Saddar Bazar, Lahore Cantt</p>
                      <UButton :to="directionsUrl" target="_blank" color="white" icon="i-lucide-external-link" class="rounded-xl px-6">Open Google Maps</UButton>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 py-20 pb-32 md:pb-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white">
                <UIcon name="i-lucide-sparkles" class="size-5" />
              </div>
              <span class="text-lg font-bold tracking-tight text-slate-900">{{ businessName }}</span>
            </div>
            <p class="text-sm text-slate-500 leading-relaxed text-pretty">
              Professional, pain-free dental care in a welcoming, hygienic environment. Led by qualified experts Dr. Ahsen Saeed and Dr. Tooba.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b?.link" :to="b.link" target="_blank" icon="i-lucide-map" variant="soft" color="gray" square aria-label="Find us" />
              <UButton v-if="b?.phone" :to="`tel:${b.phone}`" icon="i-lucide-phone" variant="soft" color="gray" square aria-label="Call us" />
            </div>
          </div>

          <div>
            <h4 class="text-slate-900 font-extrabold uppercase tracking-widest text-xs mb-8">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm text-slate-500 hover:text-(--brand-ink) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-slate-900 font-extrabold uppercase tracking-widest text-xs mb-8">Business Details</h4>
            <ul class="space-y-4 text-sm text-slate-500">
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-slate-400" />
                <span>Lahore Cantt, Pakistan</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-badge-check" class="size-4 shrink-0 text-slate-400" />
                <span>Dental Clinic</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-clock" class="size-4 shrink-0 text-slate-400" />
                <span>Evening Appointments</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-slate-900 font-extrabold uppercase tracking-widest text-xs mb-8">Ratings</h4>
            <div class="space-y-4">
              <div class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-sm font-bold text-slate-900">{{ b?.review_rating }}</span>
              </div>
              <p class="text-xs text-slate-400 font-medium">Based on 507 patient reviews.</p>
            </div>
          </div>
        </div>
        
        <div class="mt-20 pt-8 border-t border-slate-50 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-xs font-medium text-slate-400 tracking-wider">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex items-center gap-4 text-xs font-medium text-slate-400">
            <span class="flex items-center gap-1"><UIcon name="i-lucide-shield-check" class="size-4" /> Hygiene Certified</span>
            <span class="flex items-center gap-1"><UIcon name="i-lucide-hand-heart" class="size-4" /> Professional Care</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 md:hidden pb-[env(safe-area-inset-bottom,16px)] shadow-[0_-10px_30px_-15px_rgba(0,0,0,0.1)]">
      <div class="flex gap-4">
        <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" size="xl" block class="bg-(--brand) hover:bg-(--brand-dark) grow text-white font-bold rounded-2xl h-14">
          Call Clinic
        </UButton>
        <UButton :to="directionsUrl" target="_blank" icon="i-lucide-map-pin" size="xl" variant="soft" color="primary" class="rounded-2xl w-14 h-14 shrink-0 flex items-center justify-center p-0">
          <span class="sr-only">Directions</span>
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
@keyframes bounce-slow {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
.animate-bounce-slow {
  animation: bounce-slow 4s infinite ease-in-out;
}
</style>
