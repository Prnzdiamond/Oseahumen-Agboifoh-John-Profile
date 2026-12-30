<template>
  <NuxtLayout>
    <Analytics />
    <NuxtPage />
  </NuxtLayout>
</template>

<script setup>
import { useTheme } from '~/composables/useTheme'
import { Analytics } from '@vercel/analytics/nuxt'
import { useOwnerStore } from '~/stores/ownerStore'
import { useFilterStore } from '~/stores/filterStore'
import { computed, onMounted, ref, watch } from 'vue'

const ownerStore = useOwnerStore()
const filterStore = useFilterStore()
const isOwnerLoaded = ref(false)

// Base SEO configuration
const siteUrl = 'https://oseahumen-agboifoh-john.vercel.app'
const defaultTitle = 'Oseahumen Agboifoh John – Full-stack Developer'
const defaultDescription = 'Full-stack web developer (Laravel, FastAPI, Vue, React) based in Nigeria. I build clean, scalable web apps.'
const defaultImage = 'https://oseahumen-agboifoh-john.vercel.app/og.jpg'

// Computed values for dynamic content
const owner = computed(() => ownerStore.owner)

const dynamicTitle = computed(() => {
  if (!isOwnerLoaded.value || !owner.value?.name) return defaultTitle
  return `${owner.value.name} – ${owner.value.headline || 'Full-stack Developer'}`
})

const dynamicDescription = computed(() => {
  if (!isOwnerLoaded.value || !owner.value?.bio) return defaultDescription
  return owner.value.bio.slice(0, 160) // SEO optimal length
})

// One fixed 1200x630 card for link previews: chat apps often fail on the large
// portrait avatar file served by the API.
const dynamicImage = defaultImage

const keywords = computed(() => {
  if (!isOwnerLoaded.value || !owner.value?.tech_stack) {
    return 'Laravel, FastAPI, Vue, React, Full-stack Developer, Web Development'
  }
  return owner.value.tech_stack.map(tech => tech.technology || tech.name || tech).join(', ')
})


// Set initial SEO head
useHead({
  title: dynamicTitle,
  meta: [
    { name: 'description', content: dynamicDescription },
    
    // Basic SEO
    { name: 'author', content: () => owner.value?.name || 'Oseahumen Agboifoh John' },
    { name: 'keywords', content: keywords },
    { name: 'robots', content: 'index, follow' },
    { name: 'googlebot', content: 'index, follow' },
    
    // Open Graph
    { property: 'og:title', content: dynamicTitle },
    { property: 'og:description', content: dynamicDescription },
    { property: 'og:image', content: dynamicImage },
    { property: 'og:image:width', content: '1200' },
    { property: 'og:image:height', content: '630' },
    { property: 'og:image:alt', content: () => `${owner.value?.name || 'Developer'} - Portfolio Preview` },
    { property: 'og:url', content: siteUrl },
    { property: 'og:type', content: 'website' },
    { property: 'og:site_name', content: () => `${owner.value?.name || 'Developer'} Portfolio` },
    { property: 'og:locale', content: 'en_US' },

    // Twitter Card
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:title', content: dynamicTitle },
    { name: 'twitter:description', content: dynamicDescription },
    { name: 'twitter:image', content: dynamicImage },
    { name: 'twitter:image:alt', content: () => `${owner.value?.name || 'Developer'} - Portfolio Preview` },
    { name: 'twitter:site', content: () => owner.value?.social_links?.twitter || '@the_PrnzDiamond' },
    { name: 'twitter:creator', content: () => owner.value?.social_links?.twitter || '@the_PrnzDiamond' },

    // App specific
    { name: 'application-name', content: () => `${owner.value?.name || 'Developer'} Portfolio` },
    { name: 'msapplication-TileColor', content: '#3B82F6' },
    { name: 'theme-color', content: '#3B82F6' },
  ],
  link: [
    // NOTE: no global canonical here. A site-wide canonical pointing at siteUrl
    // silently canonicalises every page to the homepage unless each page
    // overrides it — which is exactly the bug this removal fixes. Each page now
    // sets its own canonical via usePageMeta / its own useHead.

    // Favicon and app icons
    { rel: 'icon', type: 'image/x-icon', href: '/favicon.ico' },
    { rel: 'icon', type: 'image/png', sizes: '32x32', href: '/favicon-32x32.png' },
    { rel: 'icon', type: 'image/png', sizes: '16x16', href: '/favicon-16x16.png' },
    { rel: 'apple-touch-icon', sizes: '180x180', href: '/apple-touch-icon.png' },
    { rel: 'manifest', href: '/site.webmanifest' },
    
    // Preconnect for performance
    { rel: 'preconnect', href: 'https://res.cloudinary.com' },
    { rel: 'dns-prefetch', href: 'https://res.cloudinary.com' },
    { rel: 'preconnect', href: 'https://oseahumen-agboifoh-john.duckdns.org' },
  ],
  script: [
  // 👤 PERSON SCHEMA (without publisher)
  {
    hid: 'structured-data-person',
    type: 'application/ld+json',
    innerHTML: JSON.stringify({
      "@context": "https://schema.org",
      "@type": "Person",
      "name": "Agboifoh Oseahumen John",
      "alternateName": "Prnzdiamond",
      "url": "https://oseahumen-agboifoh-john.vercel.app",
      "image": "https://oseahumen-agboifoh-john.vercel.app/google.jpg",
      "jobTitle": "Full-stack Web Developer",
      "worksFor": {
        "@type": "Organization",
        "name": "Freelance / Remote"
      },
      "sameAs": [
        "https://github.com/Prnzdiamond",
        "https://www.linkedin.com/in/oseahumen-agboifoh-b97aa8261",
        "mailto:oseahumenagboifoh@gmail.com"
      ],
      "address": {
        "@type": "PostalAddress",
        "addressLocality": "Lagos",
        "addressCountry": "Nigeria"
      },
      "knowsAbout": [
        "Laravel", "PHP", "FastAPI", "Python",
        "Vue.js", "Nuxt.js", "React.js", "Next.js",
        "MongoDB", "MySQL", "PostgreSQL",
        "TailwindCSS", "REST APIs", "Full-stack Development"
      ]
    })
  },

  // 🌐 WEBSITE SCHEMA (for publisher)
  {
    type: 'application/ld+json',
    innerHTML: JSON.stringify({
      "@context": "https://schema.org",
      "@type": "WebSite",
      "name": "Oseahumen Agboifoh John",
      "url": "https://oseahumen-agboifoh-john.vercel.app",
      "publisher": {
        "@type": "Person",
        "name": "Agboifoh Oseahumen John",
        "image": {
          "@type": "ImageObject",
          "url": "https://oseahumen-agboifoh-john.vercel.app/google.jpg"
        }
      }
    })
  },

  // BREADCRUMB and FAQ schema are homepage-only — see the route-scoped useHead
  // below. They must not be stamped onto project pages (a FAQPage on a page
  // whose visible content is not an FAQ is a structured-data mismatch).
]

,
__dangerouslyDisableSanitizersByTagID: {
  'ld-json': ['innerHTML']
}

})

// ── Homepage-only structured data ─────────────────────────────────────────────
// BreadcrumbList (site nav) and FAQPage belong on '/' only.
const route = useRoute()
useHead(() => (route.path !== '/' ? {} : {
  script: [
  // 🧭 BREADCRUMB SCHEMA
  {
    type: 'application/ld+json',
    children: `{
      "@context": "https://schema.org",
      "@type": "BreadcrumbList",
      "itemListElement": [
        {
          "@type": "ListItem",
          "position": 1,
          "name": "Home",
          "item": "https://oseahumen-agboifoh-john.vercel.app"
        },
        {
          "@type": "ListItem",
          "position": 2,
          "name": "About",
          "item": "https://oseahumen-agboifoh-john.vercel.app/about"
        },
        {
          "@type": "ListItem",
          "position": 3,
          "name": "Projects",
          "item": "https://oseahumen-agboifoh-john.vercel.app/projects"
        },
        {
          "@type": "ListItem",
          "position": 4,
          "name": "Contact",
          "item": "https://oseahumen-agboifoh-john.vercel.app/contact"
        }
      ]
    }`
  },

  // ❓ FAQ SCHEMA
  {
    type: 'application/ld+json',
    children: `{
      "@context": "https://schema.org",
      "@type": "FAQPage",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Who is Oseahumen Agboifoh John?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Oseahumen Agboifoh John, also known as Prnzdiamond, is a full-stack web developer based in Nigeria who builds scalable web apps using Laravel, FastAPI, Vue, React, and MongoDB."
          }
        },
        {
          "@type": "Question",
          "name": "What technologies does Oseahumen specialize in?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "He specializes in Laravel (PHP), FastAPI (Python), Django (Python), Vue.js, Nuxt.js, React.js, MongoDB, MySQL, PostgreSQL, and modern development tools like Docker and Git."
          }
        },
        {
          "@type": "Question",
          "name": "Can Oseahumen handle both frontend and backend development?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes, he is a full-stack developer comfortable building complete systems — from frontend interfaces with Vue or React, to backend APIs and logic with Laravel or FastAPI."
          }
        },
        {
          "@type": "Question",
          "name": "What kind of projects has he worked on?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "He has worked on business dashboards, chat platforms, AI-powered agents, financial copilot systems, and custom CMS platforms across various industries."
          }
        },
        {
          "@type": "Question",
          "name": "Is Oseahumen available for freelance or contract work?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes, he is open to freelance or remote contract work, especially in building SaaS platforms, admin dashboards, or AI-powered business tools."
          }
        },
        {
          "@type": "Question",
          "name": "How can I contact Oseahumen?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "You can reach him through the contact page on his portfolio or by emailing oseahumenagboifoh@gmail.com. His GitHub and LinkedIn profiles are also linked on the site."
          }
        },
        {
          "@type": "Question",
          "name": "What sets Oseahumen apart as a developer?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "He has a strong ability to quickly learn and adapt, build from scratch with clear systems thinking, and deliver production-ready code under pressure."
          }
        },
        {
          "@type": "Question",
          "name": "Where is Oseahumen based?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "He is based in Nigeria and works with clients remotely across different time zones."
          }
        }
      ]
    }`
  }
]

,
__dangerouslyDisableSanitizersByTagID: {
  'ld-json': ['innerHTML']
}

}))

// Initialize theme
const { initTheme, setupSystemWatcher } = useTheme()

// Watch for owner data changes and update loaded state
watch(owner, (newOwner) => {
  isOwnerLoaded.value = !!newOwner
}, { immediate: true })

// Client-side initialization
onMounted(async () => {
  filterStore.init()
  // Initialize theme first (synchronous)
  initTheme()
  setupSystemWatcher()
  
  // Check if owner data is already available (from layout or other components)
  if (ownerStore.owner) {
    isOwnerLoaded.value = true
  } else {
    // Only fetch if not already available - let layout handle the main fetch
    // This is a backup in case layout doesn't load for some reason
    setTimeout(async () => {
      if (!ownerStore.owner && !ownerStore.loading) {
        try {
          await ownerStore.ensureOwner()
        } catch (error) {
          console.warn('Backup owner fetch failed:', error)
        }
      }
    }, 100)
  }
})
</script>

<style>
.page-enter-active,
.page-leave-active {
  transition: opacity 0.4s ease;
}

.page-enter-from,
.page-leave-to {
  opacity: 0;
}
</style>