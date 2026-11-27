<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { siGithub } from 'simple-icons'
import avatarImage from './assets/img/Elijah_Avatar.png'
import exodiaproImage from './assets/img/exodiapro.webp'
import goldencupemcImage from './assets/img/goldencupemc.jpg'
import resumePdf from './assets/file/Elijah_Zacarias_Resume.pdf'
import SectionParallaxDecor from './components/SectionParallaxDecor.vue'
import { skillIconByName, skillIconFill, skillUrlByName } from './skillIconData.js'

const githubIconPath = siGithub.path

const skill = (name) => ({
  name,
  icon: skillIconByName[name] ?? null,
  url: skillUrlByName[name] ?? null,
})

const projects = [
  {
    title: 'GoldenCupEMC',
    description:
      "GoldenCupEMC's website was built from the ground up as a promotional tool, aiming to boost the business's online presence and attract new customers. With no prior design elements to work from, the project required a complete start. My focus was on understanding the company's objectives, organizing the website's content, and mapping out the user experience. This approach allowed me to develop a modern, user-friendly design that clearly presented the services offered and facilitated easy communication for potential clients.",
    impact:
      'Improved brand visibility and increased user engagement by delivering a fully responsive landing page that streamlined service inquiries across all devices.',
    role: 'Front-End Web Developer',
    responsibilities: [
      'Designed and implemented a responsive landing page from the ground up',
      'Ensured cross-browser and cross-device compatibility for consistent user experience',
      'Optimized website performance, accessibility, and loading speed',
      'Translated business requirements into clean, maintainable, and scalable front-end code',
      'Implemented reusable and well-organized components to improve maintainability and scalability',
    ],
    tags: ['HTML5', 'CSS3', 'Bootstrap 5', 'JavaScript', 'PHP'],
    link: 'https://goldencupemc.netlify.app/',
    github: 'https://github.com/ElijahZacarias02/goldencupemc',
    image: goldencupemcImage,
  },

  {
    title: 'EXODiA PRO',
    description:
      "EXODiA PRO is a creative tool designed to help young idols discover their strengths and develop with confidence. The aim of the project was to create a feeling of inspiration, ease of use, and a sense of the brand's energy while still moving the user through the experience from start to finish. I collaborated with UI and UX designers throughout the project, working together on everything from user flows to layout and interactive elements. A large part of my involvement was in helping to inform how users would flow through the experience and ensuring that the design was intuitive, engaging, and motivational rather than overwhelming. Through simplicity, collaboration, and sound design principles, we were able to create a seamless digital experience that supports the development of talent, inspires creativity, and helps users feel confident as they discover and test their limits.",
    impact:
      'Successfully launched an infographic website that bridges aspiring idols, internal teams, sponsors, and event organizers through engaging visual content.',
    role: 'Full-Stack Web Developer',
    responsibilities: [
      'Developed responsive, user-friendly interfaces based on approved UI/UX designs',
      'Collaborated closely with UI/UX designers to ensure accurate implementation and visual consistency',
      'Ensured cross-browser and cross-device compatibility for a seamless user experience',
      'Built reusable, scalable components to improve maintainability and development efficiency',
      'Maintained consistent styling and layout across the entire application',
    ],
    tags: ['HTML5', 'CSS3', 'JavaScript', 'jQuery', 'CodeIgniter 3', 'MySQL'],
    link: 'https://exodiapro.com',
    github: 'https://github.com/ElijahZacarias02/exodiapro',
    image: exodiaproImage,
  },
]

const navLinks = [
  { id: 'hero', label: 'Home' },
  { id: 'about', label: 'About' },
  { id: 'skills', label: 'Skills' },
  { id: 'projects', label: 'Projects' },
  { id: 'experience', label: 'Experience' },
  { id: 'education', label: 'Education' },
  { id: 'contact', label: 'Contact' },
]

const skills = {
  'Front-End Web Development': [
    skill('HTML5'),
    skill('CSS3'),
    skill('Bootstrap 3, 4, & 5'),
    skill('Tailwind CSS'),
    skill('JavaScript'),
    skill('jQuery'),
    skill('Ajax'),
    skill('Vue'),
    skill('React'),
  ],
  'Back-End Web Development': [
    skill('PHP'),
    skill('CodeIgniter (2, 3 & 4 - MVC)'),
    skill('Laravel'),
    skill('Express.js'),
    skill('Node.js'),
    skill('MySQL'),
    skill('MongoDB'),
    skill('Supabase'),
  ],
  Tools: [
    skill('Version Control (Git & SVN)'),
    skill('GitHub'),
    skill('VS Code'),
    skill('Postman'),
  ],
}

const experience = [
  {
    role: 'L3 Technical Support Engineer',
    company: 'Xurpas Enterprise',
    period: 'Sept 2026 — Present',
    summaries: [
      'Provide Level 3 technical support for production web applications primarily developed using PHP, investigating and resolving complex issues escalated from Level 1 and Level 2 support teams.',
      'Collaborate with developers, QA engineers, and business stakeholders to investigate reported defects, validate implemented fixes, and ensure timely resolution of technical issues.',
      'Document technical incidents, troubleshooting procedures, code modifications, and implemented solutions to improve knowledge sharing and streamline future issue resolution.',
      'Maintain and enhance enterprise applications using PHP, Laravel, Vue.js, and MySQL, improving existing functionalities and supporting evolving business requirements.',
      'Review and analyze BRS, FRS, FSD, and TSD documents while coordinating with technical leads, support teams, infrastructure, QA, and business stakeholders to ensure accurate implementation of system requirements.',
    ],
  },
  {
    role: 'JavaScript Engineer',
    company: 'Aderize',
    period: 'April 2026 - July 2026',
    summaries: [
      'Developed and delivered responsive Rich Media advertisements and interactive web interfaces using JavaScript, HTML, and CSS, ensuring high-quality, cross-browser compatible solutions.',
      'Maintained and enhanced an existing codebase across multiple advertising campaigns, improving application stability, performance, and long-term maintainability.',
      'Diagnosed and resolved technical issues and bugs, minimizing disruptions and ensuring timely project delivery.',
      'Collaborated with designers, QA engineers, and project managers to successfully deliver 10+ client projects while meeting quality and deadline expectations.',
      'Translated creative designs and storyboards into interactive ad units, accurately matching brand guidelines, animation timing, and visual specifications.',
    ],
  },
  {
    role: 'Web Developer',
    company: 'Prople BPO, Inc.',
    period: 'Nov 2023 — March 2026',
    summaries: [
      'Developed and maintained web-based applications supporting finance, HR, and transaction-processing services for 10+ client accounts, ensuring stable daily operations.',
      'Optimized database queries and reporting workflows, reducing payroll and HR system load times by 40% and improving data reliability for client operations.',
      'Maintained and enhanced legacy systems used by multiple clients while introducing modern UI/UX improvements, delivering usability gains with zero downtime or service disruption.',
      'Designed and implemented automated payroll and HR reporting processes, reducing manual Excel-based reporting by 60–70% and improving overall data accuracy.',
      'Collaborated with cross-functional teams to deliver new features and resolve production issues across 5+ client-facing applications, reducing turnaround time and improving system stability.',
    ],
  },
  {
    role: 'Full-Stack Web Developer',
    company: 'LUCKY 8 STAR QUEST INC.',
    period: 'Oct 2020 — Oct 2023',
    summaries: [
      'Developed and maintained web applications supporting gaming and entertainment operations, improving system reliability and user workflows for 300+ daily active users.',
      'Automated manual operational processes using web technologies and backend systems (CodeIgniter 3, MySQL), increasing efficiency by 60% and significantly reducing repetitive tasks.',
      'Designed, managed, and optimized MySQL databases supporting high-volume daily usage, ensuring data integrity, fast query performance, and minimal downtime.',
      'Built custom APIs and integrated system modules to streamline gaming and reporting workflows, reducing data processing errors by 30–40% and enabling real-time data access.',
      'Implemented responsive web design techniques to ensure consistent performance across mobile, tablet, and desktop devices, improving usability and reducing support requests.',
    ],
  },
  {
    role: 'Front-End Web Developer',
    company: 'Freelance (Part-time)',
    period: 'June 2018 — March 2026',
    summaries: [
      'Delivered responsive, client-focused websites for 10+ freelance clients, improving usability, performance, and visual consistency across devices.',
      'Collaborated directly with clients to gather requirements, iterate on feedback, and deliver projects on schedule.',
      'Collaborated with back-end developers and web designers to improve usability.',
      'Implemented mobile-first and responsive design approaches, resulting in 20–30% higher user engagement on mobile devices.',
      'Maintained and enhanced existing websites by resolving UI issues and implementing improvements that reduced support requests by 30%.',
    ],
  },
]

const education = [
  {
    degree: 'BS INFORMATION TECHNOLOGY',
    school: 'STI COLLEGE MAKATI',
    year: '2015 - 2019',
  },
]

const activeSection = ref('hero')
const theme = ref('light')
const isLoading = ref(true)
const mobileNavOpen = ref(false)
const navToggleRef = ref(null)
const showAllProjects = ref(false)
const visibleProjects = computed(() => (showAllProjects.value ? projects : projects.slice(0, 2)))
let observer
let revealObserver
let scrollHandler = null
let parallaxRaf = null
let parallaxScheduled = false
let motionMediaQuery = null
let onMotionPreferenceChange = null
let onParallaxResize = null
let onWindowLoad = null
let onKeydown = null
let colorSchemeQuery = null
let onColorSchemeChange = null
let loadingTimeout = null
let parallaxElements = []
let parallaxContentElements = []
let parallaxImages = []

const parallaxEnabled = ref(true)
const MOBILE_PARALLAX_MAX = 768

const isMobileParallaxViewport = () => window.innerWidth <= MOBILE_PARALLAX_MAX

const cacheParallaxElements = () => {
  parallaxElements = [...document.querySelectorAll('[data-parallax-speed]')]
  parallaxContentElements = [...document.querySelectorAll('[data-parallax-content]')]
  parallaxImages = [...document.querySelectorAll('.parallax-image')]
}

const resetParallaxTransforms = () => {
  const transformedElements = [...parallaxElements, ...parallaxContentElements]
  transformedElements.forEach((el) => {
    el.style.transform = ''
  })
  parallaxImages.forEach((img) => {
    img.style.transform = ''
  })
}

const updateParallax = () => {
  if (!parallaxEnabled.value) {
    resetParallaxTransforms()
    return
  }

  const viewportHeight = window.innerHeight
  const sectionDeltas = new Map()
  const getSectionDelta = (el) => {
    const section = el.closest('section')
    if (!section) return 0
    if (sectionDeltas.has(section)) return sectionDeltas.get(section)

    const rect = section.getBoundingClientRect()
    const delta =
      rect.bottom < 0 || rect.top > viewportHeight
        ? 0
        : viewportHeight / 2 - (rect.top + rect.height / 2)
    sectionDeltas.set(section, delta)
    return delta
  }

  parallaxElements.forEach((el) => {
    const speed = parseFloat(el.getAttribute('data-parallax-speed') || '0')
    const y = getSectionDelta(el) * speed
    el.style.transform = `translate3d(0, ${y}px, 0)`
  })

  const mobile = isMobileParallaxViewport()

  parallaxContentElements.forEach((el) => {
    if (mobile) {
      el.style.transform = ''
      return
    }
    const speed = parseFloat(el.getAttribute('data-parallax-content') || '0.07')
    let y = getSectionDelta(el) * speed
    y = Math.max(-20, Math.min(20, y))
    el.style.transform = `translate3d(0, ${y}px, 0)`
  })

  parallaxImages.forEach((img) => {
    if (mobile) {
      img.style.transform = ''
      return
    }
    const frame = img.closest('.project_image')
    if (!frame) return
    const rect = frame.getBoundingClientRect()
    if (rect.bottom < 0 || rect.top > viewportHeight) {
      img.style.transform = ''
      return
    }
    const centerDelta = viewportHeight / 2 - (rect.top + rect.height / 2)
    const y = centerDelta * 0.16
    img.style.transform = `translate3d(0, ${y}px, 0) scale(1.1)`
  })
}

const contactForm = ref({
  name: '',
  email: '',
  message: '',
})
const isSubmitting = ref(false)
const submitStatus = ref(null)
const submitMessage = ref('')

const aboutExpanded = ref(false)
const aboutText =
  '6+ years of experience delivering responsive, scalable, and user-friendly web applications across finance, HR, and gaming/entertainment sectors. Built and maintained client-facing systems supporting business-critical operations, with a focus on reliability, usability, and performance. Adept at full-stack development with a track record of translating business requirements into practical, production-ready digital solutions.'
const ABOUT_PREVIEW_WORDS = 50
const aboutWords = aboutText.split(/\s+/)
const aboutPreview =
  aboutWords.length > ABOUT_PREVIEW_WORDS
    ? aboutWords.slice(0, ABOUT_PREVIEW_WORDS).join(' ') + '...'
    : aboutText
const aboutNeedsExpand = aboutWords.length > ABOUT_PREVIEW_WORDS

const PROJECT_DESC_PREVIEW_WORDS = 50
const projectDescExpanded = ref({})
const getProjectDescriptionPreview = (description, limit = PROJECT_DESC_PREVIEW_WORDS) => {
  if (!description || typeof description !== 'string') return ''
  const words = description.trim().split(/\s+/)
  if (words.length <= limit) return description
  return words.slice(0, limit).join(' ') + '...'
}
const projectDescriptionNeedsExpand = (description, limit = PROJECT_DESC_PREVIEW_WORDS) => {
  if (!description || typeof description !== 'string') return false
  return description.trim().split(/\s+/).length > limit
}
const toggleProjectDescription = (title) => {
  const current = projectDescExpanded.value
  projectDescExpanded.value = { ...current, [title]: !current[title] }
}

const submitContactForm = async () => {
  if (isSubmitting.value) return

  isSubmitting.value = true
  submitStatus.value = null
  submitMessage.value = ''

  try {
    const response = await fetch('https://formspree.io/f/xeeozznb', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        name: contactForm.value.name,
        email: contactForm.value.email,
        message: contactForm.value.message,
      }),
    })

    if (response.ok) {
      submitStatus.value = 'success'
      submitMessage.value = 'Thank you! Your message has been sent successfully.'
      contactForm.value = { name: '', email: '', message: '' }
    } else {
      throw new Error('Failed to send message')
    }
  } catch (error) {
    submitStatus.value = 'error'
    submitMessage.value = 'Sorry, there was an error sending your message. Please try again later.'
    console.error('Form submission error:', error)
  } finally {
    isSubmitting.value = false
  }
}

const downloadResume = () => {
  const link = document.createElement('a')
  link.href = resumePdf
  link.download = 'Elijah_Zacarias_Resume.pdf'
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
}

const getStoredTheme = () => {
  try {
    const stored = localStorage.getItem('theme')
    return stored === 'light' || stored === 'dark' ? stored : null
  } catch {
    return null
  }
}

const applyTheme = (value, persist = false) => {
  document.documentElement.setAttribute('data-theme', value)
  if (persist) {
    try {
      localStorage.setItem('theme', value)
    } catch {
      // Storage unavailable (e.g. private mode); theme still applies for this visit.
    }
  }
  document
    .querySelector('meta[name="theme-color"]')
    ?.setAttribute('content', value === 'dark' ? '#0f172a' : '#ffffff')
}

const closeMobileNav = (returnFocus = true) => {
  if (!mobileNavOpen.value) return
  mobileNavOpen.value = false
  if (returnFocus) {
    nextTick(() => navToggleRef.value?.focus())
  }
}

const handleNavClick = (id) => {
  closeMobileNav(false)
  const el = document.getElementById(id)
  if (el) {
    const header = document.querySelector('.topbar')
    const headerHeight = header ? header.offsetHeight : 20
    const elementPosition = el.getBoundingClientRect().top + window.scrollY
    const offsetPosition = elementPosition - headerHeight - 20

    window.scrollTo({
      top: offsetPosition,
      behavior: 'smooth',
    })
  }
}

const toggleMobileNav = () => {
  const willOpen = !mobileNavOpen.value
  mobileNavOpen.value = willOpen
  if (willOpen) {
    nextTick(() => {
      document.getElementById('mobile-navigation')?.querySelector('a')?.focus()
    })
  }
}

const toggleTheme = () => {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
  applyTheme(theme.value, true)
}

const toggleProjects = () => {
  showAllProjects.value = !showAllProjects.value
  nextTick(() => {
    cacheParallaxElements()
    window.dispatchEvent(new Event('resize'))
  })
}

onMounted(() => {
  colorSchemeQuery = window.matchMedia('(prefers-color-scheme: dark)')
  theme.value = getStoredTheme() ?? (colorSchemeQuery.matches ? 'dark' : 'light')
  applyTheme(theme.value)

  // Follow live OS theme changes until the visitor picks a theme themselves.
  onColorSchemeChange = (event) => {
    if (getStoredTheme()) return
    theme.value = event.matches ? 'dark' : 'light'
    applyTheme(theme.value)
  }
  colorSchemeQuery.addEventListener('change', onColorSchemeChange)

  document.body.style.overflow = 'hidden'

  const hideLoading = () => {
    loadingTimeout = window.setTimeout(() => {
      isLoading.value = false
      document.body.style.overflow = ''
      requestAnimationFrame(updateParallax)
    }, 700)
  }

  if (document.readyState === 'complete') {
    hideLoading()
  } else {
    onWindowLoad = hideLoading
    window.addEventListener('load', onWindowLoad, { once: true })
  }

  const sections = document.querySelectorAll('section[id]')
  const intersectingSections = new Map()

  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          intersectingSections.set(entry.target.id, entry.intersectionRatio)
        } else {
          intersectingSections.delete(entry.target.id)
        }
      })

      if (intersectingSections.size > 0) {
        const maxEntry = Array.from(intersectingSections.entries()).reduce((a, b) =>
          a[1] > b[1] ? a : b,
        )
        activeSection.value = maxEntry[0]
      }
    },
    {
      root: null,
      threshold: [0, 0.1, 0.25, 0.5, 0.75, 1],
      rootMargin: '-15% 0px -50% 0px',
    },
  )

  sections.forEach((section) => observer.observe(section))

  const revealTargets = document.querySelectorAll(
    [
      '.panel_header',
      '.about_content',
      '.skills',
      '.projects_grid',
      '.projects_actions',
      '.experience',
      '.contact_header',
      '.contact_content',
    ].join(','),
  )

  revealObserver = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (!entry.isIntersecting) return
        entry.target.classList.add('reveal-item--visible')
        revealObserver.unobserve(entry.target)
      })
    },
    {
      threshold: 0.12,
      rootMargin: '0px 0px -8% 0px',
    },
  )

  revealTargets.forEach((element) => {
    element.classList.add('reveal-item')
    revealObserver.observe(element)
  })

  const refreshParallaxSetting = () => {
    const reducedMotion = motionMediaQuery?.matches ?? false
    parallaxEnabled.value = !reducedMotion
    updateParallax()
  }

  onParallaxResize = () => {
    cacheParallaxElements()
    refreshParallaxSetting()
  }

  cacheParallaxElements()
  motionMediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
  onMotionPreferenceChange = () => refreshParallaxSetting()
  motionMediaQuery.addEventListener('change', onMotionPreferenceChange)
  window.addEventListener('resize', onParallaxResize, { passive: true })
  refreshParallaxSetting()

  scrollHandler = () => {
    if (!parallaxScheduled) {
      parallaxScheduled = true
      parallaxRaf = requestAnimationFrame(() => {
        parallaxScheduled = false
        updateParallax()
      })
    }
  }
  window.addEventListener('scroll', scrollHandler, { passive: true })

  onKeydown = (event) => {
    if (event.key === 'Escape' && mobileNavOpen.value) {
      closeMobileNav()
    }
  }
  document.addEventListener('keydown', onKeydown)

  updateParallax()
})

watch(isLoading, (loading) => {
  if (!loading) {
    requestAnimationFrame(updateParallax)
  }
})

onBeforeUnmount(() => {
  if (observer) observer.disconnect()
  if (revealObserver) revealObserver.disconnect()
  if (scrollHandler) {
    window.removeEventListener('scroll', scrollHandler)
  }
  if (parallaxRaf) {
    cancelAnimationFrame(parallaxRaf)
  }
  if (loadingTimeout) {
    clearTimeout(loadingTimeout)
  }
  if (onWindowLoad) {
    window.removeEventListener('load', onWindowLoad)
  }
  if (onKeydown) {
    document.removeEventListener('keydown', onKeydown)
  }
  if (colorSchemeQuery && onColorSchemeChange) {
    colorSchemeQuery.removeEventListener('change', onColorSchemeChange)
  }
  document.body.style.overflow = ''
  if (motionMediaQuery && onMotionPreferenceChange) {
    motionMediaQuery.removeEventListener('change', onMotionPreferenceChange)
  }
  if (onParallaxResize) {
    window.removeEventListener('resize', onParallaxResize)
  }
})
</script>

<template>
  <Transition name="loading-fade">
    <div v-if="isLoading" class="loading-page" aria-live="polite" aria-busy="true">
      <div class="loading-content">
        <div class="loading-spinner" aria-hidden="true"></div>
        <p class="loading-name">Elijah Zacarias</p>
        <p class="loading-label">Loading...</p>
      </div>
    </div>
  </Transition>

  <div class="page" :class="{ 'mobile-nav-open': mobileNavOpen, 'page-ready': !isLoading }">
    <header class="topbar">
      <div class="topbar_inner">
        <div class="brand">Elijah Zacarias</div>
        <nav class="nav nav_desktop" aria-label="Main navigation">
          <a
            v-for="link in navLinks"
            :key="link.id"
            :href="`#${link.id}`"
            :class="[{ active: activeSection === link.id }]"
            :aria-current="activeSection === link.id ? 'page' : undefined"
            @click.prevent="handleNavClick(link.id)"
          >
            {{ link.label }}
          </a>
        </nav>
        <div class="topbar_actions">
          <div class="nav_socials" aria-label="Social links">
            <a
              class="nav_social_link"
              href="https://linkedin.com/in/ebzacarias"
              target="_blank"
              rel="noopener noreferrer"
              aria-label="LinkedIn (opens in a new tab)"
              title="LinkedIn"
            >
              <svg
                width="17"
                height="17"
                viewBox="0 0 24 24"
                fill="currentColor"
                aria-hidden="true"
              >
                <path
                  d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"
                />
              </svg>
            </a>
            <a
              class="nav_social_link"
              href="https://github.com/ElijahZacarias02"
              target="_blank"
              rel="noopener noreferrer"
              aria-label="GitHub (opens in a new tab)"
              title="GitHub"
            >
              <svg
                width="17"
                height="17"
                viewBox="0 0 24 24"
                fill="currentColor"
                aria-hidden="true"
              >
                <path :d="githubIconPath" />
              </svg>
            </a>
          </div>
          <button
            class="toggle"
            type="button"
            @click="toggleTheme"
            :aria-label="`Switch to ${theme === 'light' ? 'dark' : 'light'} mode`"
          >
            <span class="toggle_icon" aria-hidden="true">
              <svg
                v-if="theme === 'light'"
                class="toggle_svg"
                width="20"
                height="20"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.75"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <circle cx="12" cy="12" r="4" />
                <path
                  d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41"
                />
              </svg>
              <svg
                v-else
                class="toggle_svg"
                width="20"
                height="20"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.75"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z" />
              </svg>
            </span>
            <span class="toggle_label">{{ theme === 'light' ? 'Dark' : 'Light' }} Mode</span>
          </button>
          <button
            ref="navToggleRef"
            class="nav_toggle"
            type="button"
            aria-label="Toggle menu"
            :aria-expanded="mobileNavOpen"
            aria-controls="mobile-navigation"
            @click="toggleMobileNav"
          >
            <span class="nav_toggle_bar" :class="{ open: mobileNavOpen }"></span>
            <span class="nav_toggle_bar" :class="{ open: mobileNavOpen }"></span>
            <span class="nav_toggle_bar" :class="{ open: mobileNavOpen }"></span>
          </button>
        </div>
      </div>
      <Transition name="mobile-nav">
        <div
          v-if="mobileNavOpen"
          class="nav_backdrop"
          aria-hidden="true"
          @click="closeMobileNav(false)"
        ></div>
      </Transition>
      <Transition name="mobile-nav-slide">
        <nav
          v-if="mobileNavOpen"
          id="mobile-navigation"
          class="nav nav_mobile"
          aria-label="Mobile navigation"
        >
          <div class="nav_mobile_brand">Elijah Zacarias</div>
          <a
            v-for="link in navLinks"
            :key="link.id"
            :href="`#${link.id}`"
            :class="[{ active: activeSection === link.id }]"
            :aria-current="activeSection === link.id ? 'page' : undefined"
            @click.prevent="handleNavClick(link.id)"
          >
            {{ link.label }}
          </a>
          <div class="nav_mobile_socials">
            <a
              href="https://linkedin.com/in/ebzacarias"
              target="_blank"
              rel="noopener noreferrer"
              aria-label="LinkedIn (opens in a new tab)"
            >
              LinkedIn
            </a>
            <a
              href="https://github.com/ElijahZacarias02"
              target="_blank"
              rel="noopener noreferrer"
              aria-label="GitHub (opens in a new tab)"
            >
              GitHub
            </a>
          </div>
        </nav>
      </Transition>
    </header>

    <main class="content">
      <section class="hero section-parallax-wrap section-parallax-wrap--hero" id="hero">
        <SectionParallaxDecor variant="hero" />
        <div class="hero_inner section-parallax__inner">
          <div class="hero_copy" data-parallax-content="0.1">
            <div class="hero_greeting hero-intro hero-intro--1">
              <span class="greeting-text">Hello There!</span>
            </div>
            <h1 class="hero-intro hero-intro--2">I'm <span class="grad">Elijah Zacarias</span></h1>
            <p class="hero_subtitle hero-intro hero-intro--3">Full-Stack Web Developer</p>
            <p class="intro-text hero-intro hero-intro--4">
              I develop intuitive, user-friendly web applications tailored to client requirements,
              with a strong focus on detail, scalability, and performance.
            </p>
            <div class="hero_actions hero-intro hero-intro--5">
              <a class="button primary" href="#" @click.prevent="downloadResume"
                >Download my resume</a
              >
              <a class="button ghost" href="#projects" @click.prevent="handleNavClick('projects')"
                >View Projects</a
              >
              <a class="button ghost" href="#contact" @click.prevent="handleNavClick('contact')"
                >Contact Me</a
              >
            </div>
          </div>
          <div class="hero_card hero-intro hero-intro--avatar" data-parallax-content="-0.08">
            <img
              :src="avatarImage"
              alt="Elijah Zacarias"
              class="hero_avatar"
              width="200"
              height="200"
              fetchpriority="high"
              decoding="async"
            />
          </div>
        </div>
      </section>

      <section class="panel section-parallax-wrap" id="about">
        <SectionParallaxDecor variant="about" />
        <div class="section-parallax__inner">
          <div class="panel_header">
            <h2>About Me</h2>
          </div>
          <div class="about_content" data-parallax-content="0.04">
            <p class="intro-text">
              {{ aboutExpanded ? aboutText : aboutPreview }}
            </p>
            <button
              v-if="aboutNeedsExpand"
              type="button"
              class="about_see_more"
              :aria-expanded="aboutExpanded"
              @click="aboutExpanded = !aboutExpanded"
            >
              <span class="about_see_more_text">{{ aboutExpanded ? 'See less' : 'See more' }}</span>
              <span
                class="about_see_more_icon"
                :class="{ expanded: aboutExpanded }"
                aria-hidden="true"
              >
                <svg
                  width="16"
                  height="16"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <polyline points="6 9 12 15 18 9"></polyline>
                </svg>
              </span>
            </button>
          </div>
        </div>
      </section>

      <section class="panel section-parallax-wrap" id="skills">
        <SectionParallaxDecor variant="skills" />
        <div class="section-parallax__inner">
          <div class="panel_header">
            <h2>Tech Stacks</h2>
          </div>
          <div class="skills" data-parallax-content="0.035">
            <div v-for="(items, category) in skills" :key="category" class="skill-block">
              <h3>
                <span class="skill-icon" aria-hidden="true">
                  <svg
                    v-if="category === 'Front-End Web Development'"
                    class="skill-category-svg"
                    width="22"
                    height="22"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.6"
                    stroke-linejoin="round"
                  >
                    <rect x="3.5" y="3.5" width="7" height="7" rx="1" />
                    <rect x="13.5" y="3.5" width="7" height="7" rx="1" />
                    <rect x="3.5" y="13.5" width="7" height="7" rx="1" />
                    <rect x="13.5" y="13.5" width="7" height="7" rx="1" />
                  </svg>
                  <svg
                    v-else-if="category === 'Back-End Web Development'"
                    class="skill-category-svg"
                    width="22"
                    height="22"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.6"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <ellipse cx="12" cy="6" rx="7" ry="2.5" />
                    <path d="M5 6v5c0 1.38 3.13 2.5 7 2.5s7-1.12 7-2.5V6" />
                    <path d="M5 11v5c0 1.38 3.13 2.5 7 2.5s7-1.12 7-2.5v-5" />
                  </svg>
                  <svg
                    v-else
                    class="skill-category-svg"
                    width="22"
                    height="22"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.6"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path
                      d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"
                    />
                  </svg>
                </span>
                {{ category }}
              </h3>
              <div class="tags">
                <component
                  :is="item.url ? 'a' : 'span'"
                  v-for="item in items"
                  :key="item.name"
                  class="tag"
                  :class="{ 'tag--link': item.url }"
                  :href="item.url || undefined"
                  :target="item.url ? '_blank' : undefined"
                  :rel="item.url ? 'noopener noreferrer' : undefined"
                  :aria-label="item.url ? `${item.name} (opens in new tab)` : undefined"
                >
                  <svg
                    v-if="item.icon"
                    class="tag-icon-svg"
                    width="16"
                    height="16"
                    viewBox="0 0 24 24"
                    role="img"
                    aria-hidden="true"
                  >
                    <title>{{ item.icon.title }}</title>
                    <path
                      :fill="skillIconFill(item.icon.hex, theme === 'dark')"
                      :d="item.icon.path"
                    />
                  </svg>
                  {{ item.name }}
                </component>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="panel section-parallax-wrap" id="projects">
        <SectionParallaxDecor variant="projects" />
        <div class="section-parallax__inner">
          <div class="panel_header">
            <h2>Projects</h2>
          </div>
          <div class="projects_grid" data-parallax-content="0.03">
            <article v-for="project in visibleProjects" :key="project.title" class="project_card">
              <div v-if="project.image" class="project_image">
                <img
                  class="parallax-image"
                  :src="project.image"
                  :alt="project.title"
                  loading="lazy"
                  decoding="async"
                />
              </div>
              <div v-else class="project_image_placeholder">
                <svg
                  width="48"
                  height="48"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.5"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
                  <circle cx="8.5" cy="8.5" r="1.5"></circle>
                  <polyline points="21 15 16 10 5 21"></polyline>
                </svg>
              </div>
              <div class="project_content">
                <div class="project_header">
                  <div>
                    <h3 class="project_title">{{ project.title }}</h3>
                    <p v-if="project.role" class="project_role">
                      <strong>Role:</strong> {{ project.role }}
                    </p>
                  </div>
                </div>
                <p class="project_description">
                  {{
                    projectDescExpanded[project.title]
                      ? project.description
                      : getProjectDescriptionPreview(project.description)
                  }}
                </p>
                <button
                  v-if="projectDescriptionNeedsExpand(project.description)"
                  type="button"
                  class="about_see_more project_see_more"
                  :aria-expanded="!!projectDescExpanded[project.title]"
                  @click="toggleProjectDescription(project.title)"
                >
                  <span class="about_see_more_text">
                    {{ projectDescExpanded[project.title] ? 'See less' : 'See more' }}
                  </span>
                  <span
                    class="about_see_more_icon"
                    :class="{ expanded: projectDescExpanded[project.title] }"
                    aria-hidden="true"
                  >
                    <svg
                      width="16"
                      height="16"
                      viewBox="0 0 24 24"
                      fill="none"
                      stroke="currentColor"
                      stroke-width="2"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    >
                      <polyline points="6 9 12 15 18 9"></polyline>
                    </svg>
                  </span>
                </button>
                <p v-if="project.impact" class="project_impact">{{ project.impact }}</p>
                <div
                  v-if="project.responsibilities && project.responsibilities.length"
                  class="project_responsibilities"
                >
                  <p class="project_responsibilities_title"><strong>Responsibilities:</strong></p>
                  <ul class="project_responsibilities_list">
                    <li v-for="(resp, idx) in project.responsibilities" :key="idx">{{ resp }}</li>
                  </ul>
                </div>
                <div class="project_tags">
                  <span v-for="tag in project.tags" :key="tag" class="project_tag">{{ tag }}</span>
                </div>
                <div class="project_buttons">
                  <a
                    v-if="project.link && project.link !== '#'"
                    :href="project.link"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="button primary project_button"
                  >
                    <svg
                      class="project_button_icon"
                      width="18"
                      height="18"
                      viewBox="0 0 24 24"
                      fill="none"
                      stroke="currentColor"
                      stroke-width="2"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      aria-hidden="true"
                    >
                      <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6" />
                      <polyline points="15 3 21 3 21 9" />
                      <line x1="10" y1="14" x2="21" y2="3" />
                    </svg>
                    Live demo
                  </a>
                  <a
                    v-if="project.github"
                    :href="project.github"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="button ghost project_button"
                  >
                    <svg
                      class="project_button_icon"
                      width="18"
                      height="18"
                      viewBox="0 0 24 24"
                      fill="none"
                      stroke="currentColor"
                      stroke-width="2"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      aria-hidden="true"
                    >
                      <polyline points="16 18 22 12 16 6" />
                      <polyline points="8 6 2 12 8 18" />
                    </svg>
                    Source code
                  </a>
                  <span
                    v-else-if="project.link && project.link === '#'"
                    class="button ghost project_button disabled"
                  >
                    Source available upon request
                  </span>
                </div>
              </div>
            </article>
          </div>
          <div v-if="projects.length > 2" class="projects_actions">
            <button type="button" class="button ghost" @click="toggleProjects">
              {{ showAllProjects ? 'View fewer projects' : 'View more projects' }}
            </button>
          </div>
        </div>
      </section>

      <section class="panel section-parallax-wrap" id="experience">
        <SectionParallaxDecor variant="experience" />
        <div class="section-parallax__inner">
          <div class="panel_header">
            <h2>Experience</h2>
          </div>
          <div class="experience" data-parallax-content="0.035">
            <div class="timeline">
              <div v-for="item in experience" :key="item.role" class="timeline_item">
                <div class="timeline_dot" />
                <div class="timeline_content">
                  <p class="eyebrow">{{ item.period }}</p>
                  <h4>{{ item.role }} — {{ item.company }}</h4>
                  <ul class="timeline_summaries">
                    <li v-for="(summary, index) in item.summaries" :key="index" class="muted">
                      {{ summary }}
                    </li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="panel section-parallax-wrap" id="education">
        <SectionParallaxDecor variant="education" />
        <div class="section-parallax__inner">
          <div class="panel_header">
            <h2>Education</h2>
          </div>
          <div class="experience" data-parallax-content="0.035">
            <div class="timeline">
              <div v-for="item in education" :key="item.degree" class="timeline_item">
                <div class="timeline_dot" />
                <div class="timeline_content">
                  <p class="eyebrow">{{ item.year }}</p>
                  <h4>{{ item.degree }} | {{ item.school }}</h4>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="cta section-parallax-wrap section-parallax-wrap--contact" id="contact">
        <SectionParallaxDecor variant="contact" />
        <div class="section-parallax__inner">
          <div class="contact_header">
            <p class="eyebrow">Let's Make It Happen</p>
            <h2>Have a project in mind?</h2>
            <p class="intro-text">
              I'm ready to help bring your project to life. Share your objectives and deadlines, and
              we'll plan the best approach together.
            </p>
            <p class="availability">
              <strong>Open to:</strong> Full-time opportunities • Freelance projects
            </p>
          </div>
          <div class="contact_content" data-parallax-content="0.04">
            <form class="contact_form" @submit.prevent="submitContactForm">
              <div class="form_group">
                <label for="name">Name</label>
                <input
                  id="name"
                  type="text"
                  v-model="contactForm.name"
                  required
                  placeholder="Your name"
                  :disabled="isSubmitting"
                />
              </div>
              <div class="form_group">
                <label for="email">Email</label>
                <input
                  id="email"
                  type="email"
                  v-model="contactForm.email"
                  required
                  placeholder="your.email@example.com"
                  :disabled="isSubmitting"
                />
              </div>
              <div class="form_group">
                <label for="message">Message</label>
                <textarea
                  id="message"
                  v-model="contactForm.message"
                  required
                  rows="5"
                  placeholder="Tell me about your project..."
                  :disabled="isSubmitting"
                ></textarea>
              </div>
              <div
                v-if="submitMessage"
                class="form_status"
                :class="submitStatus"
                role="status"
                aria-live="polite"
              >
                {{ submitMessage }}
              </div>
              <button type="submit" :disabled="isSubmitting" class="button primary contact_submit">
                {{ isSubmitting ? 'Sending...' : 'Send message' }}
                <svg
                  v-if="!isSubmitting"
                  class="contact_submit_icon"
                  width="16"
                  height="16"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  aria-hidden="true"
                >
                  <path d="M5 12h14" />
                  <path d="m13 6 6 6-6 6" />
                </svg>
              </button>
            </form>
            <div class="contact_social">
              <h3>Connect with me</h3>
              <div class="social_links">
                <a
                  class="button ghost social_link"
                  href="https://linkedin.com/in/ebzacarias"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="#0077b5">
                    <path
                      d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"
                    ></path>
                  </svg>
                  <span>LinkedIn</span>
                </a>
                <a
                  class="button ghost social_link"
                  href="https://github.com/ElijahZacarias02"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                    <path :d="githubIconPath"></path>
                  </svg>
                  <span>GitHub</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div class="footer_content">
        <div class="footer_brand">
          <p class="footer_name">Elijah Zacarias</p>
          <p class="footer_tagline">Full-Stack Web Developer</p>
        </div>
        <div class="footer_links">
          <a
            class="footer_link"
            href="https://linkedin.com/in/ebzacarias"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="LinkedIn"
          >
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
              <path
                d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"
              ></path>
            </svg>
          </a>
          <a
            class="footer_link"
            href="https://github.com/ElijahZacarias02"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="GitHub"
          >
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
              <path :d="githubIconPath"></path>
            </svg>
          </a>
        </div>
        <div class="footer_copyright">
          <p>&copy; {{ new Date().getFullYear() }} Elijah Zacarias. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
