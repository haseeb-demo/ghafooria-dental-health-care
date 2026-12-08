
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback static data matching the provided JSON structure
const fallbackData = {
  longitude: 67.0301875,
  input_id: "12c775b1-e667-454e-8ef0-c797b5dd80b7",
  link: "https://www.google.com/maps/place/ghafooria+dental+health+care/data=!4m7!3m6!1s0x3eb33f86578a267f:0xca4ff8a1febd7fb1!8m2!3d24.8741875!4d67.0301875!16s%2Fg%2F11j138447m!19sChIJfyaKV4Y_sz4RsX-9_qH4T8o?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "14578143893468839857",
  title: "ghafooria dental health care",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "V2FJ+M35 ghafooria dental health care, Tailor, Street, Soldier Bazaar Parsi Colony Saddar, Karachi, Pakistan",
  open_hours: {
    Friday: ["7–11 PM"],
    Monday: ["11 AM–2 PM", "7–11 PM"],
    Saturday: ["11 AM–2 PM", "7–11 PM"],
    Sunday: ["Closed"],
    Thursday: ["11 AM–2 PM", "7–11 PM"],
    Tuesday: ["11 AM–2 PM", "7–11 PM"],
    Wednesday: ["11 AM–2 PM", "7–11 PM"]
  },
  web_site: "",
  phone: "+92 332 3486044",
  review_count: 16,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 16 },
  latitude: 24.874187499999998,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe4Jlu5kh8iHHZ1niKsyRrAKuDjo5PJrpK1PtbnSWKg_XgVpdW0L9egPw301aFerOJOMvLBGoJDpb9x8o6_lo25L3jVik1qbQgC3VElm8PdmiFaxh1Lwzk_RvcqbY-qxiyx0bTma_QoK0f1=w408-h544-k-no",
  complete_address: {
    borough: "Soldier Bazaar Parsi Colony Saddar",
    street: "V2FJ+M35 Tailor, Street",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Lets growtogether",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUz5ND47GdDsm0S1anJEvtoADehR6C8CHJeP4Cs8cJKgZkwEqA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "This is the first time I've come across a dentist who explains everything so thoroughly, what the problem is and why it's happening. With most doctors, you have to keep asking questions, and they often don't tell you what the actual issue is. Dr. Misbah is truly wonderful, MashaAllah. I'm extremely satisfied with her service. Even though her clinic is quite far from my home, I still go to her, because distance doesn't matter once you trust your doctor. May Allah reward you all with the best of rewards. Ameen.",
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2pSUVJuWk1NV2RJUVhOQ01WSTRaREpmTkZKdGNHYxAB",
      published_at: "2026-10-04T14:45:53.359327Z"
    },
    {
      Name: "Khadija Ashfaq",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLIm3AfHlkfc8eS8SU-OF7op96EbpXgJwPnh6tjGCtqsxuxQA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I honestly cannot thank Dr. Misbah enough for the amazing care and treatment she has given me. She is not only an exceptionally skilled dentist but also such a kind, caring, and wonderful doctor, MashaAllah. ❤️ Ever since she treated my teeth, she has truly made my life so much easier. No matter where I am in the world, whenever I need dental treatment, she is the one I trust and always go back to. My family also receives treatment from her, and we all have such a wonderful experience every time.",
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT214VVdIUnZSM1ZsYTJkMldsVjZjelJOUnpoblgyYxAB",
      published_at: "2026-08-22T09:20:42.94065Z"
    },
    {
      Name: "Hasan Yousuf Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUB8eJXZxBLHD11t7azkN2kS1_iP7wlIQkyN5IciTH0Ar8zsb10Tw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience at Ghafooria Dental Care Clinic in Karachi. Dr. Hafsa Mirza and the team are truly excellent—highly professional, knowledgeable, caring, and very friendly. Highly recommended to anyone looking for a skilled and trustworthy doctor.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfrn4rryXRrUeweRA6AAcnE1WwtAxWC4OAmVtq44AR_AfkEGCl5Ff7DqWcXYH8USD-V3QxaU2eun6kquVs-VbYHwM6oPELbpScS6e6vaeXr71gKrjL5x9_BsLR3ggngCrpNS9J0-fCkgyjV=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLe4Jlu5kh8iHHZ1niKsyRrAKuDjo5PJrpK1PtbnSWKg_XgVpdW0L9egPw301aFerOJOMvLBGoJDpb9x8o6_lo25L3jVik1qbQgC3VElm8PdmiFaxh1Lwzk_RvcqbY-qxiyx0bTma_QoK0f1=k-no"
      ],
      When: "Edited 3 weeks ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUQ2d05uYzZ3RRAB",
      published_at: "2021-09-17T16:47:48.289235Z"
    },
    {
      Name: "Sadaf Mansoor",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKx91zdEwcL0TDIjPj4v-67v_p6RK4oDiSqj0Pc7z6DKE-voMs=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "When I finally went to Dr. Misbah, she listened to my concerns with so much patience, accurately diagnosed the dental problem, and provided the absolute best treatment. My teeth feel so much better now. Highly recommended❤️",
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2w5SWRUWk9VMU5LVkY5c1QzQndkV0pGTFZCZllYYxAB",
      published_at: "2026-08-30T16:39:49.599153Z"
    }
  ]
}

const b = computed(() => live.value || fallbackData)

// SEO & Metadata
const pageTitle = computed(() => `${b.value?.title || 'Ghafooria Dental Health Care'} | Dental Clinic in Karachi`)
const pageDescription = computed(() => 'Professional dental health care clinic in Karachi offering expert treatments, patient-focused consultations, and gentle dental services led by skilled practitioners.')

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

// Structured Data
useSchemaOrg([
  defineWebPage({
    name: pageTitle
  }),
  defineWebSite({
    name: computed(() => b.value?.title || 'Ghafooria Dental Health Care')
  }),
  defineLocalBusiness({
    name: computed(() => b.value?.title || 'Ghafooria Dental Health Care'),
    image: computed(() => b.value?.thumbnail || ''),
    telephone: computed(() => b.value?.phone || ''),
    address: {
      '@type': 'PostalAddress',
      streetAddress: computed(() => b.value?.complete_address?.street || ''),
      addressLocality: computed(() => b.value?.complete_address?.city || 'Karachi'),
      addressRegion: computed(() => b.value?.complete_address?.state || ''),
      postalCode: computed(() => b.value?.complete_address?.postal_code || ''),
      addressCountry: computed(() => b.value?.complete_address?.country || 'PK')
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: computed(() => b.value?.latitude || 24.8741875),
      longitude: computed(() => b.value?.longitude || 67.0301875)
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Saturday'],
        opens: '11:00',
        closes: '14:00'
      },
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '19:00',
        closes: '23:00'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: computed(() => b.value?.review_rating || 5),
      reviewCount: computed(() => b.value?.review_count || 16)
    }
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Today's Day for Hours Highlighting
const currentDayName = ref('')
onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

// Gallery Images Extraction
const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    for (const img of b.value.images) {
      if (typeof img === 'string' && img.trim()) imgs.push(img)
    }
  }
  if (Array.isArray(b.value?.user_reviews)) {
    for (const rev of b.value.user_reviews) {
      if (Array.isArray(rev?.Images)) {
        for (const img of rev.Images) {
          if (typeof img === 'string' && img.trim()) imgs.push(img)
        }
      }
    }
  }
  // Deduplicate and limit to 9
  return Array.from(new Set(imgs)).slice(0, 9)
})

// Normalized Reviews
const allReviews = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews
    .filter((r: any) => typeof r?.Description === 'string' && r.Description.trim().length > 0)
    .slice(0, 6)
})

// Map URL
const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = encodeURIComponent(b.value?.address || 'Karachi, Pakistan')
  return `https://maps.google.com/maps?q=${addr}&z=15&output=embed`
})

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

const handleContactSubmit = () => {
  // Honeypot check
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'
  formErrorMsg.value = ''

  const businessEmail = Array.isArray(b.value?.emails) && b.value.emails[0] ? b.value.emails[0] : 'contact@ghafooriadental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const phonePart = contactForm.value.phone.trim() ? `\nPhone: ${contactForm.value.phone.trim()}` : ''
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}${phonePart}\n\nMessage:\n${message}`)

  try {
    window.location.href = `mailto:${businessEmail}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMsg.value = 'Could not open your email application. Please contact us directly by phone or email.'
  }
}

// FAQ Items
const faqItems = [
  {
    q: 'What are your clinic opening hours?',
    a: 'We are open Saturday through Thursday with morning sessions from 11 AM to 2 PM and evening sessions from 7 PM to 11 PM. Friday evenings are open from 7 PM to 11 PM. Sundays are closed.'
  },
  {
    q: 'Where is the clinic located?',
    a: 'Our clinic is located at Tailor Street, Soldier Bazaar Parsi Colony Saddar, Karachi, Pakistan.'
  },
  {
    q: 'How can I schedule an appointment?',
    a: 'You can easily reach us by phone at ' + (b.value?.phone || '+92 332 3486044') + ' or by filling out our online contact form to prepare an inquiry message.'
  },
  {
    q: 'What dental care services do you offer?',
    a: 'We provide comprehensive dental health care including expert diagnosis, restorative treatments, fillings, and gentle patient consultations led by Dr. Misbah and professional staff.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-800 antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            {{ (b?.title || 'G').charAt(0).toUpperCase() }}
          </div>
          <div>
            <span class="font-bold text-zinc-900 tracking-tight text-lg block capitalize leading-tight">
              {{ b?.title || 'Ghafooria Dental Health Care' }}
            </span>
            <span class="text-xs text-zinc-500 font-medium">
              {{ b?.category || 'Dental Clinic' }} • Karachi
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a v-if="galleryImages.length >= 3" href="#gallery" class="hover:text-zinc-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-zinc-900 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <!-- Desktop CTA -->
        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-900 bg-zinc-50 hover:bg-zinc-100 px-4 py-2.5 rounded-xl border border-zinc-200 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl shadow-xs transition-colors">
            <span>Book Consultation</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2.5 rounded-xl text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden bg-white border-b border-zinc-200 px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-800 hover:text-(--brand-ink)">About</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-800 hover:text-(--brand-ink)">Services</a>
        <a v-if="galleryImages.length >= 3" href="#gallery" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-800 hover:text-(--brand-ink)">Gallery</a>
        <a href="#reviews" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-800 hover:text-(--brand-ink)">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-800 hover:text-(--brand-ink)">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-800 hover:text-(--brand-ink)">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-800 hover:text-(--brand-ink)">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-800 hover:text-(--brand-ink)">Contact</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 py-3 bg-zinc-50 text-zinc-900 rounded-xl font-semibold border border-zinc-200">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="flex items-center justify-center gap-2 py-3 bg-(--brand) text-white rounded-xl font-semibold">
            <span>Book Consultation</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-(--brand-soft)/60 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-zinc-200 text-xs font-semibold text-zinc-700 shadow-xs">
                <UBadge variant="subtle" size="xs" color="primary" class="rounded-full">5.0 Rating</UBadge>
                <span>Trusted Dental Care in Karachi</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-zinc-900 tracking-tight text-balance leading-tight">
                {{ b?.title || 'Ghafooria Dental Health Care' }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty font-normal">
                Dedicated dental clinic providing thorough diagnostics, expert treatments, and gentle, patient-centered care in Soldier Bazaar, Karachi.
              </p>

              <!-- Highlights Badges -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <div v-if="b?.review_rating" class="flex items-center gap-1.5 bg-white px-3.5 py-2 rounded-xl border border-zinc-200 shadow-xs text-sm font-semibold text-zinc-800">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span>{{ b.review_rating }} / 5.0</span>
                  <span v-if="b?.review_count" class="text-zinc-400 font-normal">({{ b.review_count }} reviews)</span>
                </div>

                <div v-if="b?.complete_address?.city" class="flex items-center gap-1.5 bg-white px-3.5 py-2 rounded-xl border border-zinc-200 shadow-xs text-sm font-medium text-zinc-700">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink)" />
                  <span>{{ b.complete_address.city }}{{ b.complete_address.borough ? `, ${b.complete_address.borough}` : '' }}</span>
                </div>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-3 pt-4">
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-md transition-all hover:scale-[1.02] active:scale-[0.98]"
                >
                  <span>Book Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
                <a 
                  v-if="b?.phone" 
                  :href="`tel:${b.phone}`" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white hover:bg-zinc-50 text-zinc-900 font-semibold border border-zinc-300 shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-(--brand)/20 to-sky-200/40 rounded-3xl blur-2xl -z-10"></div>
                <div class="aspect-4/3 sm:aspect-square lg:aspect-4/5 rounded-3xl overflow-hidden bg-zinc-100 border border-zinc-200 shadow-xl">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    alt="Ghafooria Dental Health Care clinic view" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center text-zinc-400 bg-zinc-50">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand-ink) mb-4 opacity-80" />
                    <span class="font-semibold text-zinc-700 text-lg">{{ b?.title || 'Dental Clinic' }}</span>
                    <span class="text-sm mt-1">Professional Care & Consultations</span>
                  </div>
                </div>

                <!-- Floating Badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl border border-zinc-200 shadow-lg hidden sm:flex items-center gap-3">
                  <div class="size-12 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                    <UIcon name="i-lucide-shield-check" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500 font-medium">Patient Satisfaction</div>
                    <div class="text-base font-bold text-zinc-900">100% 5-Star Reviews</div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-zinc-100 [&:not(:first-child)]:border-l">
            
            <div class="px-2">
              <div class="text-2xl sm:text-3xl font-extrabold text-zinc-900">5.0 <span class="text-amber-400 text-xl">★</span></div>
              <div class="text-xs sm:text-sm text-zinc-500 font-medium mt-1">Google Rating ({{ b?.review_count || 16 }} reviews)</div>
            </div>

            <div class="px-2">
              <div class="text-2xl sm:text-3xl font-extrabold text-zinc-900">Specialist</div>
              <div class="text-xs sm:text-sm text-zinc-500 font-medium mt-1">Thorough Diagnosis & Care</div>
            </div>

            <div class="px-2">
              <div class="text-2xl sm:text-3xl font-extrabold text-zinc-900">Karachi</div>
              <div class="text-xs sm:text-sm text-zinc-500 font-medium mt-1">Soldier Bazaar Location</div>
            </div>

            <div class="px-2">
              <div class="text-2xl sm:text-3xl font-extrabold text-zinc-900">Flexible</div>
              <div class="text-xs sm:text-sm text-zinc-500 font-medium mt-1">Morning & Evening Hours</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight text-balance">
                Patient-focused dental care grounded in thorough explanation and trust
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                At {{ b?.title || 'Ghafooria Dental Health Care' }}, we believe that visiting the dentist should be reassuring and transparent. Patients consistently highlight our thorough diagnostic approach—where every dental issue and treatment plan is explained clearly before proceeding.
              </p>
              <p class="text-zinc-600 text-base leading-relaxed">
                Whether you require regular check-ups, dental fillings, or specialized dental care, our experienced clinical team is dedicated to gentle, pain-free procedures that put your comfort first.
              </p>

              <div class="grid sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 bg-white p-4 rounded-2xl border border-zinc-200/80 shadow-xs">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Detailed Explanations</h3>
                    <p class="text-xs text-zinc-500 mt-0.5">Understand every step of your dental care.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 bg-white p-4 rounded-2xl border border-zinc-200/80 shadow-xs">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-heart" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Gentle & Caring</h3>
                    <p class="text-xs text-zinc-500 mt-0.5">Patient comfort prioritized in every visit.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200 shadow-xl space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Clinic Quick Information</h3>
                
                <div class="space-y-4 divide-y divide-zinc-100">
                  <div class="flex items-center justify-between pt-3 first:pt-0">
                    <span class="text-sm font-medium text-zinc-500">Category</span>
                    <span class="text-sm font-semibold text-zinc-900">{{ b?.category || 'Dental Clinic' }}</span>
                  </div>

                  <div class="flex items-center justify-between pt-3">
                    <span class="text-sm font-medium text-zinc-500">Phone</span>
                    <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-sm font-semibold text-(--brand-ink) hover:underline">
                      {{ b.phone }}
                    </a>
                    <span v-else class="text-sm text-zinc-400">Not provided</span>
                  </div>

                  <div class="flex items-center justify-between pt-3">
                    <span class="text-sm font-medium text-zinc-500">Location</span>
                    <span class="text-sm font-semibold text-zinc-900 text-right max-w-[240px] truncate">
                      {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}
                    </span>
                  </div>

                  <div class="flex items-center justify-between pt-3">
                    <span class="text-sm font-medium text-zinc-500">Overall Rating</span>
                    <div class="flex items-center gap-1 text-sm font-bold text-zinc-900">
                      <span class="text-amber-500">★</span>
                      <span>{{ b?.review_rating || 5.0 }} / 5.0 ({{ b?.review_count || 16 }} reviews)</span>
                    </div>
                  </div>
                </div>

                <div class="pt-4">
                  <a href="#contact" class="w-full inline-flex items-center justify-center gap-2 py-3 bg-zinc-900 hover:bg-zinc-800 text-white font-semibold rounded-xl transition-colors">
                    <span>Contact Clinic</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Our Dental Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
              Comprehensive Dental & Oral Health Care
            </h2>
            <p class="text-zinc-600 text-base">
              Professional dental treatments tailored to your oral health needs with gentle care and clear explanations.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            
            <div class="bg-zinc-50 hover:bg-white p-8 rounded-3xl border border-zinc-200/80 hover:border-zinc-300 transition-all shadow-xs hover:shadow-md space-y-4 group">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Comprehensive Consultations</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Thorough dental examinations where every symptom and underlying issue is explained patiently so you can make informed decisions about your oral health.
              </p>
            </div>

            <div class="bg-zinc-50 hover:bg-white p-8 rounded-3xl border border-zinc-200/80 hover:border-zinc-300 transition-all shadow-xs hover:shadow-md space-y-4 group">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-shield" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Dental Fillings & Restorations</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                High-quality, long-lasting dental fillings and restorative treatments designed to restore tooth integrity and comfort with years of proven durability.
              </p>
            </div>

            <div class="bg-zinc-50 hover:bg-white p-8 rounded-3xl border border-zinc-200/80 hover:border-zinc-300 transition-all shadow-xs hover:shadow-md space-y-4 group">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Preventive & Ongoing Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Professional guidance on maintaining oral hygiene, preventative maintenance, and long-term dental health for you and your family.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Gallery Section (if 3 or more images) -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Clinic & Patient Photos
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
              Visual Overview
            </h2>
            <p class="text-zinc-600 text-base">
              A glimpse into our clinic environment and shared patient moments.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="aspect-4/3 rounded-2xl overflow-hidden bg-zinc-200 shadow-sm border border-zinc-200">
              <img 
                :src="img" 
                :alt="`Clinic and patient photo ${idx + 1}`" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Why Patients Trust Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight text-balance">
                Committed to clinical excellence and patient comfort
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Reviewers frequently commend Dr. Misbah for thorough explanations, patience, and high-quality treatments that stand the test of time.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center gap-2 px-6 py-3 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl shadow-xs transition-colors">
                  <span>Schedule Your Visit</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
              <div class="bg-zinc-50 p-6 rounded-3xl border border-zinc-200/80 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-award" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-lg">Exceptionally Skilled Care</h3>
                <p class="text-zinc-600 text-sm">
                  Patients note treatments remaining in perfect condition for years, reflecting superior craftsmanship and materials.
                </p>
              </div>

              <div class="bg-zinc-50 p-6 rounded-3xl border border-zinc-200/80 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-users" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-lg">Family & Returning Patients</h3>
                <p class="text-zinc-600 text-sm">
                  Patients travel from across areas and even return from abroad because of the absolute trust they place in our clinic.
                </p>
              </div>

              <div class="bg-zinc-50 p-6 rounded-3xl border border-zinc-200/80 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-message-square" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-lg">Clear & Transparent Advice</h3>
                <p class="text-zinc-600 text-sm">
                  Every procedure and diagnosis is explained thoroughly so you understand exactly what to expect and why.
                </p>
              </div>

              <div class="bg-zinc-50 p-6 rounded-3xl border border-zinc-200/80 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-lg">Convenient Hours</h3>
                <p class="text-zinc-600 text-sm">
                  Morning and evening sessions available six days a week to accommodate your schedule.
                </p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-sky-100">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-zinc-900 tracking-tight">
            Ready for a healthier, brighter smile?
          </h2>
          <p class="text-zinc-600 text-base max-w-xl mx-auto">
            Book your consultation with Dr. Misbah today and experience professional dental care you can truly trust.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact" class="px-8 py-3.5 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl shadow-md transition-all">
              Book Appointment Now
            </a>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-8 py-3.5 bg-white hover:bg-zinc-50 text-zinc-900 font-semibold border border-zinc-300 rounded-xl shadow-xs transition-colors">
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Patient Testimonials
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
              Selected reviews from our patients
            </h2>
            <div class="flex items-center justify-center gap-2 text-amber-400 text-lg">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              <span class="font-bold text-zinc-900 ml-1">5.0 / 5.0</span>
              <span class="text-zinc-400 font-normal text-sm">({{ b?.review_count || 16 }} total Google reviews)</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-2 gap-8 max-w-5xl mx-auto">
            <div 
              v-for="(rev, idx) in allReviews" 
              :key="rev.review_id || idx" 
              class="bg-zinc-50 p-8 rounded-3xl border border-zinc-200/80 shadow-xs flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.ProfilePicture" 
                      :src="rev.ProfilePicture" 
                      :alt="rev.Name || 'Reviewer'" 
                      class="size-12 rounded-full object-cover border border-zinc-200"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-12 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-base">
                      {{ (rev.Name || 'P').charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <h3 class="font-bold text-zinc-900 text-base">{{ rev.Name || 'Satisfied Patient' }}</h3>
                      <p class="text-xs text-zinc-500">{{ rev.When || 'Verified Google Review' }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>

                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ rev.Description }}"
                </p>
              </div>

              <!-- Review Images if any -->
              <div v-if="Array.isArray(rev.Images) && rev.Images.length > 0" class="flex gap-2 pt-2">
                <div v-for="(img, imgIdx) in rev.Images" :key="imgIdx" class="size-20 rounded-xl overflow-hidden bg-zinc-200 border border-zinc-200">
                  <img :src="img" alt="Review photo" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Clinic Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-zinc-600 text-base">
              Plan your visit according to our weekly schedule.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-zinc-200 shadow-lg overflow-hidden p-6 sm:p-8">
            <div class="space-y-4 divide-y divide-zinc-100">
              <div 
                v-for="(times, day) in (b?.open_hours || {
                  Monday: ['11 AM–2 PM', '7–11 PM'],
                  Tuesday: ['11 AM–2 PM', '7–11 PM'],
                  Wednesday: ['11 AM–2 PM', '7–11 PM'],
                  Thursday: ['11 AM–2 PM', '7–11 PM'],
                  Friday: ['7–11 PM'],
                  Saturday: ['11 AM–2 PM', '7–11 PM'],
                  Sunday: ['Closed']
                })" 
                :key="day" 
                class="flex items-center justify-between pt-4 first:pt-0 pb-3 last:pb-0"
                :class="{ 'bg-(--brand-soft)/50 -mx-6 px-6 sm:-mx-8 sm:px-8 py-4 rounded-xl border-y border-sky-100': currentDayName === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="font-semibold text-zinc-900 text-base">{{ day }}</span>
                  <UBadge v-if="currentDayName === day" variant="subtle" size="xs" color="primary" class="rounded-md">Today</UBadge>
                </div>
                <div class="text-right">
                  <template v-if="Array.isArray(times)">
                    <div v-for="(slot, sIdx) in times" :key="sIdx" class="text-sm font-medium text-zinc-700">
                      {{ slot }}
                    </div>
                  </template>
                  <span v-else class="text-sm font-medium text-zinc-500">{{ times }}</span>
                </div>
              </div>
            </div>

            <div class="mt-8 pt-6 border-t border-zinc-100 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-zinc-500">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink)" />
                <span>Timezone: {{ b?.timezone || 'Asia/Karachi' }}</span>
              </div>
              <a href="#contact" class="font-semibold text-(--brand-ink) hover:underline flex items-center gap-1">
                <span>Call to confirm timings</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
                Clinic Location & Directions
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                {{ b?.address || 'V2FJ+M35 ghafooria dental health care, Tailor, Street, Soldier Bazaar Parsi Colony Saddar, Karachi, Pakistan' }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-400 font-medium">Phone Number</div>
                    <a :href="`tel:${b.phone}`" class="text-sm font-bold text-zinc-900 hover:text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-400 font-medium">Area</div>
                    <div class="text-sm font-bold text-zinc-900">{{ b?.complete_address?.borough || 'Soldier Bazaar Saddar, Karachi' }}</div>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="b?.link || `https://maps.google.com/?q=${encodeURIComponent(b?.address || 'ghafooria dental health care Karachi')}`" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center gap-2 px-6 py-3.5 bg-zinc-900 hover:bg-zinc-800 text-white font-semibold rounded-xl shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Embed -->
            <div class="lg:col-span-7">
              <div class="aspect-16/10 rounded-3xl overflow-hidden border border-zinc-200 shadow-xl bg-zinc-100">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Got Questions?
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600 text-base">
              Find answers to common questions about our clinic, hours, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <div 
              v-for="(faq, idx) in faqItems" 
              key="idx" 
              class="bg-white rounded-2xl border border-zinc-200 shadow-xs overflow-hidden"
            >
              <details class="group p-6">
                <summary class="flex items-center justify-between font-bold text-zinc-900 text-lg cursor-pointer list-none select-none">
                  <span>{{ faq.q }}</span>
                  <span class="size-8 rounded-full bg-zinc-100 group-open:bg-(--brand-soft) group-open:text-(--brand-ink) flex items-center justify-center transition-transform group-open:rotate-180 shrink-0 ml-4">
                    <UIcon name="i-lucide-chevron-down" class="size-4" />
                  </span>
                </summary>
                <p class="text-zinc-600 text-sm leading-relaxed pt-4 mt-2 border-t border-zinc-100">
                  {{ faq.a }}
                </p>
              </details>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                  Get in Touch
                </div>
                <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
                  Contact {{ b?.title || 'Ghafooria Dental Health Care' }}
                </h2>
                <p class="text-zinc-600 text-base leading-relaxed">
                  Have questions or wish to book an appointment? Reach out to us directly or send a message using our form.
                </p>
              </div>

              <div class="space-y-6">
                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900">Phone Number</h3>
                    <a :href="`tel:${b.phone}`" class="text-zinc-600 hover:text-(--brand-ink) text-base mt-0.5 block font-semibold">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900">Address</h3>
                    <p class="text-zinc-600 text-sm mt-0.5 leading-relaxed">{{ b?.address || 'Soldier Bazaar Parsi Colony Saddar, Karachi' }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900">Schedule</h3>
                    <p class="text-zinc-600 text-sm mt-0.5">Sat–Thu: 11 AM–2 PM & 7–11 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200 shadow-xl">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div class="space-y-2">
                  <h3 class="text-2xl font-bold text-zinc-900">Send an Inquiry</h3>
                  <p class="text-xs text-zinc-500">Fill out the form below to prepare an email message directly to our clinic.</p>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-4">
                  <div>
                    <label for="contact-name" class="block text-sm font-semibold text-zinc-800 mb-1.5">Your Name *</label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100" 
                      autocomplete="name"
                      placeholder="Enter your full name" 
                      class="w-full px-4 py-3 bg-white border border-zinc-300 rounded-xl text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                    />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-4">
                    <div>
                      <label for="contact-email" class="block text-sm font-semibold text-zinc-800 mb-1.5">Email Address *</label>
                      <input 
                        type="email" 
                        id="contact-email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254" 
                        autocomplete="email"
                        placeholder="your.email@example.com" 
                        class="w-full px-4 py-3 bg-white border border-zinc-300 rounded-xl text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      />
                    </div>
                    <div>
                      <label for="contact-phone" class="block text-sm font-semibold text-zinc-800 mb-1.5">Phone (Optional)</label>
                      <input 
                        type="tel" 
                        id="contact-phone" 
                        v-model="contactForm.phone" 
                        maxlength="30" 
                        autocomplete="tel"
                        placeholder="+92 300 0000000" 
                        class="w-full px-4 py-3 bg-white border border-zinc-300 rounded-xl text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="contact-message" class="block text-sm font-semibold text-zinc-800 mb-1.5">Your Message *</label>
                    <textarea 
                      id="contact-message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Tell us what dental care or appointment time you need..." 
                      class="w-full px-4 py-3 bg-white border border-zinc-300 rounded-xl text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent resize-y"
                    ></textarea>
                  </div>
                </div>

                <!-- Status Feedback -->
                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm" aria-live="polite">
                  Your email app should have opened with your message ready. If it did not, please call us directly at {{ b?.phone || '+92 332 3486044' }}.
                </div>

                <div>
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl shadow-md transition-all disabled:opacity-50 min-h-[44px]"
                  >
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Inquiry via Email' }}
                  </button>
                  <p class="text-xs text-zinc-400 text-center mt-3">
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
    <footer class="bg-zinc-900 text-zinc-400 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12">
          
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-base">
                {{ (b?.title || 'G').charAt(0).toUpperCase() }}
              </div>
              <span class="text-white font-bold text-lg tracking-tight capitalize">
                {{ b?.title || 'Ghafooria Dental Health Care' }}
              </span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional dental health care clinic in Karachi offering gentle patient care, thorough consultations, and high-quality restorative treatments.
            </p>
            <div class="text-xs text-zinc-500 pt-2">
              © {{ new Date().getFullYear() }} {{ b?.title || 'Ghafooria Dental Health Care' }}. All rights reserved.
            </div>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm tracking-wider uppercase">Quick Links</h3>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm tracking-wider uppercase">Contact Info</h3>
            <ul class="space-y-3 text-sm">
              <li v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
                <a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink) shrink-0 mt-0.5" />
                <span class="text-zinc-400 text-xs leading-relaxed">{{ b?.address || 'Soldier Bazaar Parsi Colony Saddar, Karachi' }}</span>
              </li>
            </ul>
          </div>

        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 flex items-center justify-between gap-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 bg-zinc-100 hover:bg-zinc-200 text-zinc-900 rounded-xl font-semibold text-sm border border-zinc-300"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl font-semibold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
