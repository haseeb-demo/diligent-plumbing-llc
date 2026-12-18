<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * DILIGENT PLUMBING LLC - Landing Page
 * Optimized for Conversion and Local Trust
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Data Mapping
const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Diligent Plumbing LLC',
    category: cleanString(data.category) || 'Plumber',
    phone: cleanString(data.phone),
    rating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    reviews: safeArray(data.user_reviews),
    images: safeArray(data.images).map(img => typeof img === 'object' ? img.image : img).filter(Boolean),
    thumbnail: cleanString(data.thumbnail),
    address: data.address || '',
    coords: {
      lat: safeNumber(data.latitude),
      lng: safeNumber(data.longitude) || safeNumber(data.longtitude)
    },
    about: safeArray(data.about),
    website: cleanString(data.web_site),
    timezone: cleanString(data.timezone) || 'America/Chicago'
  }
})

// Helper Functions
function cleanString(val: any): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

function safeArray<T>(val: any): T[] {
  return Array.isArray(val) ? val : []
}

function safeNumber(val: any): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// SEO & Meta
const siteTitle = `${b.value.title} | Expert ${b.value.category} Services`
const siteDesc = `Trusted, 5-star plumbing services by ${b.value.title}. Specializing in dependable repairs, well water systems, and emergency service with fair, honest pricing.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: siteTitle,
  description: siteDesc,
  ogTitle: siteTitle,
  ogDescription: siteDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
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
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'Plumber',
    name: b.value.title,
    telephone: b.value.phone,
    image: b.value.thumbnail || b.value.images[0],
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.address
    },
    geo: b.value.coords.lat ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.coords.lat,
      longitude: b.value.coords.lng
    } : undefined,
    aggregateRating: b.value.rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// UI State
const isMenuOpen = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const today = ref<string | null>(null)
onMounted(() => {
  today.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
})

// Form Handling
const handleContact = () => {
  if (form.website) {
    contactStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 1000)
}

// Navigation
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

// Stock Photo Fallbacks
const stockImages = {
  hero: 'https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=1200',
  services: 'https://images.unsplash.com/photo-1504148455328-c376907d081c?auto=format&fit=crop&q=80&w=800',
  about: 'https://images.unsplash.com/photo-1621905251918-48416bd8575a?auto=format&fit=crop&q=80&w=800'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       style="--brand: #0369a1; --brand-dark: #075985; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group shrink-0" aria-label="Home">
          <UIcon name="i-lucide-droplets" class="size-7 text-(--brand-ink)" />
          <span class="text-xl font-bold tracking-tight text-gray-900">{{ b.title }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-6">
            Call {{ b.phone }}
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 text-gray-600 hover:text-(--brand-ink)"
                :aria-expanded="isMenuOpen"
                aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-200 ease-out"
                  enter-from-class="opacity-0 -translate-y-4"
                  enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in"
                  leave-from-class="opacity-100 translate-y-0"
                  leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-gray-100 px-4 py-6 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href"
             @click="isMenuOpen = false"
             class="text-lg font-medium text-gray-900 py-2 border-b border-gray-50">
            {{ link.label }}
          </a>
          <UButton v-if="b.phone" :to="`tel:${b.phone}`" block size="xl" class="bg-(--brand) mt-2">
            Call {{ b.phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main class="pt-20">
      <!-- Hero Section -->
      <section class="relative min-h-[85dvh] flex items-center overflow-hidden bg-gray-50">
        <div class="absolute inset-0">
          <img :src="b.images[0] || stockImages.hero" 
               alt="Professional Plumbing Service" 
               class="size-full object-cover object-center opacity-40 md:opacity-100 scale-105"
               fetchpriority="high"
               loading="eager"
               referrerpolicy="no-referrer">
          <div class="absolute inset-0 bg-linear-to-r from-white via-white/80 to-transparent"></div>
        </div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 md:py-32">
          <div class="max-w-2xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-semibold mb-6">
              <UIcon name="i-lucide-star" class="size-4 fill-current" />
              <span>5.0 Rated Local Plumbing Expert</span>
            </div>
            
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-gray-900 tracking-tight text-balance leading-[1.1] mb-6">
              Dependable Service <br class="hidden md:block">
              <span class="text-(--brand-ink)">Guaranteed Results.</span>
            </h1>
            
            <p class="text-lg md:text-xl text-gray-600 mb-10 text-pretty leading-relaxed">
              At {{ b.title }}, we provide expert plumbing solutions with the promptness and honesty you deserve. From urgent repairs to complex filtration systems, Dylan ensures every job is done right the first time.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 text-lg font-bold shadow-lg shadow-blue-500/20">
                Call Now: {{ b.phone }}
              </UButton>
              <UButton to="#contact" variant="outline" size="xl" class="border-gray-200 hover:bg-white px-8 py-4 text-lg font-bold">
                Get a Quote
              </UButton>
            </div>

            <div class="mt-12 flex items-center gap-8 text-sm text-gray-500 border-t border-gray-100 pt-8">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-shield-check" class="size-5 text-green-600" />
                <span>Fully Guaranteed Work</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-5 text-blue-600" />
                <span>Dependable & Prompt</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <div class="bg-white border-y border-gray-100 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <div class="text-3xl font-bold text-gray-900 mb-1">5.0</div>
            <div class="text-sm text-gray-500 uppercase tracking-widest font-semibold">Average Rating</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-gray-900 mb-1">{{ b.reviewCount }}+</div>
            <div class="text-sm text-gray-500 uppercase tracking-widest font-semibold">5-Star Reviews</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-gray-900 mb-1">Dylan</div>
            <div class="text-sm text-gray-500 uppercase tracking-widest font-semibold">Expert Technician</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-gray-900 mb-1">Local</div>
            <div class="text-sm text-gray-500 uppercase tracking-widest font-semibold">Service Area</div>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-square rounded-2xl overflow-hidden shadow-2xl">
                <img :src="stockImages.about" 
                     alt="Expert plumbing diagnostics" 
                     class="size-full object-cover"
                     loading="lazy"
                     referrerpolicy="no-referrer">
              </div>
              <div class="absolute -bottom-6 -right-6 bg-white p-6 rounded-xl shadow-xl border border-gray-50 hidden md:block">
                <div class="flex items-center gap-3 mb-2">
                  <UAvatar :src="b.thumbnail" :alt="b.title" size="lg" />
                  <div>
                    <div class="font-bold">Honest Pricing</div>
                    <div class="text-sm text-gray-500">No hidden surprises</div>
                  </div>
                </div>
              </div>
            </div>
            
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">About the Business</h2>
              <h3 class="text-4xl font-bold text-gray-900 mb-6 leading-tight">Professional Quality Without the Corporate Headache</h3>
              <p class="text-lg text-gray-600 mb-6 leading-relaxed">
                {{ b.title }} is built on a foundation of integrity and high-quality craftsmanship. Unlike large corporations, we provide a personalized touch that prioritizes the customer's needs and long-term peace of mind.
              </p>
              <p class="text-lg text-gray-600 mb-8 leading-relaxed">
                Dylan, our lead expert, has been serving both residential and commercial properties for years. Known for being prompt, dependable, and efficient, we specialize in resolving complex plumbing issues that others might overlook.
              </p>
              
              <div class="grid sm:grid-cols-2 gap-6">
                <div v-for="attr in b.about.find(a => a.id === 'offerings')?.options.filter(o => o.enabled)" :key="attr.name"
                     class="flex items-center gap-3 p-4 bg-gray-50 rounded-lg">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-600 shrink-0" />
                  <span class="font-semibold text-gray-900">{{ attr.name }}</span>
                </div>
                <div class="flex items-center gap-3 p-4 bg-gray-50 rounded-lg">
                  <UIcon name="i-lucide-wrench" class="size-6 text-blue-600 shrink-0" />
                  <span class="font-semibold text-gray-900">Well Water Systems</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">Comprehensive Plumbing Solutions</h2>
            <p class="text-lg text-gray-600">From emergency leak resolution to professional installations, we handle every aspect of your plumbing needs with precision.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-blue-50 text-blue-600 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-droplet" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">General Repairs</h4>
              <p class="text-gray-600 leading-relaxed">Expert diagnosis and repair for leaks, drips, and clogs. We use high-quality materials to ensure lasting fixes.</p>
            </div>
            
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-blue-50 text-blue-600 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-filter" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Filtration Systems</h4>
              <p class="text-gray-600 leading-relaxed">Specialized in well water systems and whole-house filtration. We help you understand the best solution for your water quality.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-blue-50 text-blue-600 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-zap" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Emergency Service</h4>
              <p class="text-gray-600 leading-relaxed">Plumbing disasters don't wait for business hours. We offer prompt, efficient response times for urgent emergencies.</p>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <UButton to="#contact" variant="ghost" class="text-(--brand-ink) font-bold text-lg hover:bg-(--brand-soft)">
              View All Services & Specializations <UIcon name="i-lucide-arrow-right" class="ml-2" />
            </UButton>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand-ink) rounded-3xl overflow-hidden shadow-2xl flex flex-col lg:flex-row">
            <div class="lg:w-1/2 p-12 md:p-20 text-white">
              <h2 class="text-3xl md:text-4xl font-bold mb-10 leading-tight">Why Our Customers Trust Us Year After Year</h2>
              
              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="size-12 rounded-full bg-white/10 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-heart" class="size-6 text-blue-300" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold mb-2">Honest & Fair Pricing</h4>
                    <p class="text-blue-100/80 leading-relaxed">We provide transparent quotes with no hidden fees. Several customers highlight our fair rates compared to corporate competitors.</p>
                  </div>
                </div>
                
                <div class="flex gap-6">
                  <div class="size-12 rounded-full bg-white/10 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-award" class="size-6 text-blue-300" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold mb-2">Guaranteed Workmanship</h4>
                    <p class="text-blue-100/80 leading-relaxed">Dylan guarantees every installation and repair, giving you the confidence that the job is truly finished.</p>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 rounded-full bg-white/10 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-user-check" class="size-6 text-blue-300" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold mb-2">Dependable & On Time</h4>
                    <p class="text-blue-100/80 leading-relaxed">Reviewers consistently mention our promptness and dependability. We respect your time and your property.</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="lg:w-1/2 relative min-h-[400px]">
              <img src="https://images.unsplash.com/photo-1621905252507-b354bc2d1d6c?auto=format&fit=crop&q=80&w=800" 
                   alt="Professional tools and service" 
                   class="size-full object-cover"
                   loading="lazy"
                   referrerpolicy="no-referrer">
              <div class="absolute inset-0 bg-blue-900/20"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <h2 class="text-3xl font-bold text-gray-900 mb-2">What Our Clients Say</h2>
              <p class="text-gray-600">Verified reviews from our local community.</p>
            </div>
            <div class="flex items-center gap-4 bg-white p-4 rounded-xl shadow-sm border border-gray-100">
              <div class="flex gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-amber-400 fill-current" />
              </div>
              <span class="font-bold text-xl">{{ b.rating }}/5.0</span>
              <span class="text-gray-400">({{ b.reviewCount }} Reviews)</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id"
                 class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 flex flex-col">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-gray-900">{{ review.Name }}</div>
                  <div class="text-xs text-gray-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex gap-0.5 mb-4 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <blockquote class="text-gray-600 italic leading-relaxed mb-6 grow">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              <div class="pt-4 border-t border-gray-50 flex items-center justify-between text-sm">
                <span class="text-gray-400 flex items-center gap-1">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-green-500" />
                  Verified Review
                </span>
                <UIcon name="i-lucide-google" class="size-4 opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-5 gap-16">
            <div class="lg:col-span-2">
              <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
              <p class="text-lg text-gray-600 mb-10 leading-relaxed">
                Need a plumber you can trust? We're ready to help with your project or emergency. Reach out via the form or call us directly.
              </p>

              <div class="space-y-6">
                <a v-if="b.phone" :href="`tel:${b.phone}`" 
                   class="flex items-center gap-4 p-6 bg-(--brand-soft) rounded-2xl border border-blue-100 hover:bg-blue-100 transition-colors group">
                  <div class="size-12 rounded-full bg-white flex items-center justify-center shrink-0 shadow-sm">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-(--brand-ink) uppercase tracking-wider">Call Directly</div>
                    <div class="text-xl font-bold text-gray-900">{{ b.phone }}</div>
                  </div>
                </a>

                <div v-if="b.timezone" class="flex items-center gap-4 p-6 bg-gray-50 rounded-2xl border border-gray-100">
                  <div class="size-12 rounded-full bg-white flex items-center justify-center shrink-0 shadow-sm">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-gray-400" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-gray-400 uppercase tracking-wider">Service Area</div>
                    <div class="text-lg font-bold text-gray-900">Greater Louisiana Area</div>
                    <div class="text-sm text-gray-500">Based in {{ b.timezone }}</div>
                  </div>
                </div>
              </div>

              <!-- Map Fallback -->
              <div v-if="b.coords.lat" class="mt-8 rounded-2xl overflow-hidden border border-gray-100 h-64 grayscale opacity-80 hover:grayscale-0 hover:opacity-100 transition-all">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0" style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${b.coords.lat},${b.coords.lng}`"
                  v-if="false"
                ></iframe>
                <!-- Placeholder Map View -->
                <div class="size-full bg-gray-100 flex flex-col items-center justify-center p-8 text-center">
                  <UIcon name="i-lucide-map" class="size-12 text-gray-300 mb-4" />
                  <p class="text-sm text-gray-500 mb-4">We are a local service provider specializing in home visits.</p>
                  <UButton :to="`https://www.google.com/maps?q=${b.coords.lat},${b.coords.lng}`" target="_blank" variant="outline" size="sm">View on Google Maps</UButton>
                </div>
              </div>
            </div>

            <div class="lg:col-span-3 bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-gray-100">
              <div v-if="contactStatus === 'success'" class="text-center py-12">
                <div class="size-20 bg-green-50 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold mb-4 text-gray-900">Ready to Send!</h3>
                <p class="text-gray-600 mb-8 max-w-sm mx-auto leading-relaxed">
                  Your email application should have opened with your message. If it didn't, please contact us directly at {{ b.phone }}.
                </p>
                <UButton @click="contactStatus = 'idle'" variant="soft">Send another message</UButton>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input type="text" v-model="form.website" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-bold text-gray-700">Full Name *</label>
                    <input type="text" id="name" v-model="form.name" required maxlength="100"
                           class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                           placeholder="John Doe">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-gray-700">Email Address *</label>
                    <input type="email" id="email" v-model="form.email" required maxlength="254"
                           class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                           placeholder="john@example.com">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-bold text-gray-700">Phone Number (Optional)</label>
                  <input type="tel" id="phone" v-model="form.phone" maxlength="30"
                         class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                         placeholder="(555) 000-0000">
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-gray-700">How can we help? *</label>
                  <textarea id="message" v-model="form.message" required rows="5" maxlength="2000"
                            class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"
                            placeholder="Please describe your plumbing issue..."></textarea>
                </div>

                <div class="pt-4">
                  <UButton type="submit" size="xl" block :loading="contactStatus === 'sending'" 
                           class="bg-(--brand) hover:bg-(--brand-dark) py-4 text-lg font-bold shadow-lg shadow-blue-500/10">
                    Prepare Message
                  </UButton>
                  <p class="text-xs text-center text-gray-400 mt-4">
                    This form will open your email application to finalize the send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-gray-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-16">Common Questions</h2>
          <div class="space-y-4">
            <UAccordion 
              color="gray"
              variant="ghost"
              size="xl"
              :items="[
                { label: 'Do you offer emergency services?', content: 'Yes, we understand that plumbing issues often happen at the worst times. We prioritize emergency repairs to prevent further property damage.' },
                { label: 'Are your quotes free and accurate?', content: 'We provide transparent, honest pricing for our services. Depending on the complexity, we provide clear estimates before any work begins.' },
                { label: 'Do you handle well water systems?', content: 'Yes! We specialize in well water filtration and systems, helping you ensure your home has clean, reliable water.' },
                { label: 'What is your service area?', content: 'We are based in the America/Chicago timezone and serve the greater local region with residential and commercial plumbing services.' }
              ]"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-300 pt-20 pb-32 md:pb-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 text-white mb-6">
              <UIcon name="i-lucide-droplets" class="size-6" />
              <span class="text-xl font-bold">{{ b.title }}</span>
            </div>
            <p class="max-w-sm text-gray-400 leading-relaxed mb-8">
              A dedicated, 5-star local plumber providing high-quality repairs and honest service. Dylan guarantees his work and prides himself on dependability.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="white" variant="soft" icon="i-lucide-phone" size="sm">Call Us</UButton>
              <UButton to="#contact" color="white" variant="soft" icon="i-lucide-mail" size="sm">Email Us</UButton>
            </div>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Local Service</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex gap-2">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0 opacity-50" />
                <span>Mon - Sun: Contact for Availability</span>
              </li>
              <li class="flex gap-2">
                <UIcon name="i-lucide-check-circle" class="size-5 shrink-0 text-green-500" />
                <span>Licensed & Guaranteed</span>
              </li>
              <li class="flex gap-2">
                <UIcon name="i-lucide-award" class="size-5 shrink-0 text-amber-500" />
                <span>5.0 Star Rated Plumber</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-10 border-t border-gray-800 flex flex-col md:flex-row justify-between items-center gap-6 text-sm text-gray-500">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 p-4 bg-white/80 backdrop-blur-xl border-t border-gray-100 pb-[env(safe-area-inset-bottom,16px)]">
      <div class="flex gap-3">
        <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" block class="bg-(--brand) text-white font-bold h-14 grow">
          <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
        </UButton>
        <UButton to="#contact" size="xl" variant="soft" class="h-14 font-bold">
          <UIcon name="i-lucide-mail" />
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0369a1;
  --brand-dark: #075985;
  --brand-soft: #f0f9ff;
  --brand-ink: #0c4a6e;
}

body {
  @apply antialiased text-gray-900 bg-white;
}

h1, h2, h3, h4 {
  @apply tracking-tight;
}

.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}
</style>
</template>
