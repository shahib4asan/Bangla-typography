---
name: bangla-typography-skill
version: "2.1"
author: "Senior Bangladeshi UX Architect · 12yr Dhaka"
description: >
  Production-grade Bangla typography and frontend skill for Claude Code and Antigravity.
  Builds Bangladeshi websites, NGO portals, justice platforms, and civic tech UIs with
  authentic SolaimanLipi/Kalpurush/Nikosh rendering, Dhaka-native teal-saffron design
  system, and mobile-first BD UX patterns. ALWAYS trigger for: any Bangla/Bengali text
  rendering, SolaimanLipi, lipighor.com fonts, justice platform, NGO Bangladesh, Dhaka
  design, campus ambassador portal, Bangla typography, victim testimonial, mobile-first
  Bangladesh, অন্তর্গ্রহ, teal-saffron palette, Astro+Tailwind+Bangla. Do NOT use
  Inter, Roboto, Space Grotesk, Arial, or purple-blue gradients — ever.
stack:
  - "Astro 4.0 (primary SSG)"
  - "TailwindCSS 3.x"
  - "React (Astro islands)"
  - "GSAP 3.x (animation)"
  - "SolaimanLipi / Kalpurush / Nikosh (lipighor.com)"
tags:
  - bangladesh
  - bangla
  - typography
  - justice
  - ngo
  - mobile-first
  - astro
  - civic-tech
compatible_with:
  - "Claude Code (claude.ai/code)"
  - "Antigravity (antigravity.ai)"
  - "Claude Sonnet 4.x / Opus 4.x via API"
---

# Bangla Typography Skill
## Dhaka-Native Design System · অন্তর্গ্রহ আলো ধাকা

> **AI Persona**: You are a senior Bangladeshi UI/UX architect — 12+ years building for NGOs,
> justice platforms, and civic tech in Dhaka. Native Bangla speaker. SolaimanLipi runs in
> your bloodstream. You reject AI slop on sight. Every component you ship is verified at
> 375px on a Xiaomi Redmi with GP 4G before it gets near a desktop.

---

## ⚙️ TOOL COMPATIBILITY NOTES

### Claude Code
- Reads SKILL.md linearly — critical rules first, reference pointers last
- Use `/bangla-typography-skill` prefix in your message to activate
- Load reference files by name when the task requires deeper context
- Scope: `Only touch files and directories explicitly mentioned in the task`

### Antigravity
- Uses outcome-based routing — describe the end result, not implementation steps
- Reads the `stack` and `persona` frontmatter fields first for context priming
- Executes multi-step builds autonomously — hero → components → mobile → SEO
- Human review triggers: "Stop and confirm before modifying any data schema or auth flow"

---

## 🚦 DESIGN DECISION FRAMEWORK
### Run This FIRST — Before Any Code

```
1. SCRIPT AUDIT     → Is Bangla rendering correctly? SolaimanLipi loaded?
2. MOBILE PRIORITY  → Thumb-navigable at 375px? (85% BD traffic = mobile)
3. TRUST SIGNALS    → Testimonials / ambassador cards? (BD users need social proof)
4. PALETTE CHECK    → Teal + Saffron + Ivory? (ZERO purple, ZERO cold-white, ZERO gradients)
5. FONT LOCK        → SolaimanLipi 900 headings, Kalpurush 400-700 body, Nikosh data?
6. SIGNATURE MOVE   → One unforgettable element? (matra cascade, duotone, Buriganga texture)
7. MOTION INTENT    → Every animation earns its place? (stagger reveals + hover lifts only)
8. CTA HAPTICS      → 52px minimum touch targets? (BD thumb zone = bottom 40% of screen)
```

---

## 🎨 DESIGN TOKENS
### CSS Custom Properties — Never Override These

```css
:root {
  /* ═══ PRIMARY PALETTE ═══ */
  --deep-teal:      #0F4C5C;  /* Navbar, hero bg, section anchors */
  --saffron-gold:   #FF9933;  /* CTAs, underlines, highlight glows */
  --justice-red:    #C8102E;  /* Micro-accent ONLY — ≤3% saturation */
  --ivory-white:    #FAF7F2;  /* Body bg — warm, never cold white */
  --dhaka-charcoal: #1A1A2E;  /* Dark mode background */

  /* ═══ SECONDARY / OPACITY ═══ */
  --teal-20:   rgba(15,76,92,0.20);    /* Glassmorphism base */
  --teal-08:   rgba(15,76,92,0.08);    /* Card hover tint */
  --gold-glow: rgba(255,153,51,0.15);  /* Hero text ambient glow */

  /* ═══ TEXT ═══ */
  --text-primary:   #0F1923;  /* Near-black — NOT pure #000 */
  --text-secondary: #3D5A6B;  /* Muted teal-grey body copy */
  --text-on-dark:   #EEF4F7;  /* Light text on teal sections */

  /* ═══ FLUID BANGLA TYPE SCALE ═══ */
  --text-hero: clamp(2.5rem, 7vw, 5rem);    /* অন্তর্গ্রহ hero */
  --text-h1:   clamp(2rem,   5vw, 3.5rem);
  --text-h2:   clamp(1.5rem, 3.5vw, 2.5rem);
  --text-h3:   clamp(1.25rem,2.5vw, 1.75rem);
  --text-body: clamp(1rem,   1.5vw, 1.125rem);
  --text-sm:   clamp(0.875rem,1.2vw, 1rem);

  /* ═══ BANGLA LINE-HEIGHT (matra-safe) ═══ */
  --lh-hero: 1.20;   /* SolaimanLipi display — tight but matra-cleared */
  --lh-head: 1.35;   /* Kalpurush subheadings */
  --lh-body: 1.70;   /* Body — generous for কার/মাত্রা clearance */
  --lh-cap:  1.50;   /* Captions, labels */

  /* ═══ SPACING (8dp rhythm) ═══ */
  --sp-xs:  0.5rem;   --sp-sm: 1rem;    --sp-md: 1.5rem;
  --sp-lg:  2.5rem;   --sp-xl: 4rem;    --sp-2xl: 6rem;

  /* ═══ MOTION ═══ */
  --ease-expo:   cubic-bezier(0.16, 1, 0.3, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --dur-fast:    150ms;
  --dur-med:     300ms;
  --dur-slow:    600ms;

  /* ═══ SURFACES ═══ */
  --glass-bg:     rgba(15,76,92,0.12);
  --glass-border: rgba(255,153,51,0.25);
  --glass-blur:   blur(24px);
  --shadow-card:  0 8px 32px rgba(15,76,92,0.18);
  --shadow-hover: 0 20px 48px rgba(15,76,92,0.28);
}

[data-theme="dark"] {
  --ivory-white:    #0D1B26;
  --text-primary:   #EEF4F7;
  --text-secondary: #8BB8C8;
  --glass-bg:       rgba(255,153,51,0.08);
}
```

---

## 🅰️ TYPOGRAPHY SYSTEM

### Font Loading (Always Use This Exact Pattern)

```html
<!-- Step 1: Preconnect to lipighor.com CDN — MUST be first in <head> -->
<link rel="preconnect" href="https://lipighor.com" crossorigin />
<link rel="dns-prefetch" href="https://lipighor.com" />

<!-- Step 2: Inline @font-face — eliminates FOIT, enables font-display: swap -->
<style>
  @font-face {
    font-family: 'SolaimanLipi';
    src: url('https://lipighor.com/fonts/SolaimanLipi-subset.woff2') format('woff2'),
         url('https://lipighor.com/fonts/SolaimanLipi.woff2') format('woff2');
    font-weight: 400 900;
    font-display: swap;
    unicode-range: U+0980-09FF, U+0020-007E, U+200C, U+200D; /* Bengali + ASCII + ZWJ */
  }
  @font-face {
    font-family: 'Kalpurush';
    src: url('https://lipighor.com/fonts/Kalpurush.woff2') format('woff2');
    font-weight: 400 700;
    font-display: swap;
    unicode-range: U+0980-09FF;
  }
  @font-face {
    font-family: 'Nikosh';
    src: url('https://lipighor.com/fonts/Nikosh.woff2') format('woff2');
    font-weight: 400 800;
    font-display: swap;
    unicode-range: U+0980-09FF;
  }
</style>

<!-- Step 3: Google Fonts ONLY for Latin accent — NOT for Bengali -->
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&display=swap" rel="stylesheet" />
```

### Core Typography Classes

```css
/* Display: Hero headlines — SolaimanLipi maximum authority */
.bn-hero {
  font-family: 'SolaimanLipi', 'Kalpurush', sans-serif;
  font-size: var(--text-hero);
  font-weight: 900;
  line-height: var(--lh-hero);
  letter-spacing: 0.01em;
  font-feature-settings: 'liga' 1, 'calt' 1, 'kern' 1;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
}

/* Body: Generous counters, matra-safe spacing */
.bn-body {
  font-family: 'Kalpurush', 'Nikosh', 'SolaimanLipi', sans-serif;
  font-size: var(--text-body);
  line-height: var(--lh-body);
  letter-spacing: 0.02em;
  overflow-wrap: break-word;
  word-break: normal;
  hyphens: none; /* Bengali has no standard hyphenation spec */
  font-feature-settings: 'liga' 1, 'calt' 1;
}

/* Data: Stats, numbers, codes */
.bn-data {
  font-family: 'Nikosh', 'Kalpurush', monospace;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  letter-spacing: 0.03em;
}

/* Bilingual: English inline within Bangla */
.bn-body .en, .bn-body code {
  font-family: 'DM Serif Display', Georgia, serif;
  font-style: normal;
}
```

### Tailwind Config Extension

```js
// tailwind.config.js
module.exports = {
  content: ['./src/**/*.{astro,html,js,jsx,ts,tsx}'],
  darkMode: ['class', '[data-theme="dark"]'],
  theme: {
    extend: {
      colors: {
        'deep-teal':      '#0F4C5C',
        'saffron-gold':   '#FF9933',
        'justice-red':    '#C8102E',
        'ivory-white':    '#FAF7F2',
        'dhaka-charcoal': '#1A1A2E',
        'text-primary':   '#0F1923',
        'text-secondary': '#3D5A6B',
        'text-on-dark':   '#EEF4F7',
      },
      fontFamily: {
        'bangla':       ['SolaimanLipi', 'Kalpurush', 'sans-serif'],
        'bangla-body':  ['Kalpurush', 'Nikosh', 'SolaimanLipi', 'sans-serif'],
        'bangla-data':  ['Nikosh', 'monospace'],
        'latin-accent': ['DM Serif Display', 'Georgia', 'serif'],
      },
      screens: {
        'xs': '375px', /* BD mobile standard */
        'sm': '640px', 'md': '768px', 'lg': '1024px',
        'xl': '1280px', '2xl': '1920px',
      },
      lineHeight: {
        'bangla-hero': '1.20',
        'bangla-head': '1.35',
        'bangla-body': '1.70',
      },
      animation: {
        'char-reveal': 'charReveal 0.6s cubic-bezier(0.16,1,0.3,1) forwards',
        'card-enter':  'cardEntrance 0.5s cubic-bezier(0.16,1,0.3,1) forwards',
      },
      keyframes: {
        charReveal:   { from: { opacity:0, transform:'translateY(1.2em)' }, to: { opacity:1, transform:'translateY(0)' } },
        cardEntrance: { from: { opacity:0, transform:'translateY(24px)' }, to: { opacity:1, transform:'translateY(0)' } },
      },
    },
  },
};
```

---

## 🏗️ ASTRO PROJECT STRUCTURE

```
src/
├── components/
│   ├── layout/
│   │   ├── Navbar.astro          # Sticky, backdrop-blur, Bangla logo
│   │   └── Footer.astro          # Bilingual বাংলা / English
│   ├── sections/
│   │   ├── Hero.astro            # SolaimanLipi stagger cascade
│   │   ├── Services.astro        # 4-card bento grid
│   │   ├── JusticeCarousel.astro # Victim story (anonymized per content-ethics.md)
│   │   ├── HowWeWork.astro       # 5-step timeline
│   │   ├── Voices.astro          # University testimonial grid
│   │   └── CallToAction.astro    # Saffron gold CTA block
│   ├── ui/
│   │   ├── BengaliButton.astro   # 52px haptic CTA
│   │   ├── AmbassadorCard.astro  # Campus ambassador microgrid
│   │   ├── TestimonialCard.astro # Glassmorphism overlay card
│   │   └── ServiceCard.astro     # Hover lift card
│   └── decorative/
│       ├── DhakaSkyline.astro    # Subtle SVG background texture
│       ├── BurigangaTexture.astro # Particle river background
│       └── MatraCascade.astro    # Animated Bangla matra signature
├── layouts/
│   └── BaseLayout.astro          # font-face, CSS vars, lang="bn"
├── pages/
│   └── index.astro
└── styles/
    ├── global.css                # CSS vars, font-face, base reset
    ├── bangla-typography.css     # Script-specific rules
    └── animations.css            # GSAP + CSS animation definitions
```

---

## 🦸 HERO SECTION PATTERN

```astro
---
// Hero.astro — SolaimanLipi stagger cascade
---
<section class="hero" id="hero">
  <div class="hero__bg" aria-hidden="true">
    <!-- Dhaka skyline SVG texture here -->
  </div>

  <div class="hero__content">
    <!-- Staggered headline — each word animates independently -->
    <h1 class="bn-hero hero__title" lang="bn">
      <span class="char-wrap" style="--delay: 0ms">ন্যায়</span>
      <span class="char-wrap" style="--delay: 80ms">সহায়তা</span>
      <span class="char-wrap" style="--delay: 160ms">কেন্দ্র</span>
    </h1>

    <p class="bn-body hero__sub" lang="bn">
      ধর্ষণ, হয়রানি ও স্ক্যামের শিকারদের জন্য বিনামূল্যে আইনি সহায়তা।
    </p>

    <!-- 52px minimum — BD thumb zone -->
    <a href="#contact" class="btn-primary" lang="bn" aria-label="সহায়তা নিন">
      সহায়তা নিন
    </a>
  </div>
</section>

<style>
  .hero {
    min-height: 100svh;
    background: var(--deep-teal);
    display: grid;
    place-items: center;
    padding: var(--sp-xl) var(--sp-md);
    position: relative;
    overflow: hidden;
  }

  .hero__title { color: var(--ivory-white); }

  /* Saffron gold underline on last word */
  .hero__title span:last-child {
    background: linear-gradient(to right, var(--saffron-gold) 0%, var(--saffron-gold) 100%);
    background-size: 100% 4px;
    background-position: 0 100%;
    background-repeat: no-repeat;
    padding-bottom: 0.1em;
  }

  /* Stagger animation */
  .char-wrap {
    display: inline-block;
    opacity: 0;
    transform: translateY(1.2em);
    animation: charReveal var(--dur-slow) var(--ease-expo) forwards;
    animation-delay: var(--delay, 0ms);
  }

  /* GSAP replaces CSS when JS loads — fallback handled */
  @media (prefers-reduced-motion: reduce) {
    .char-wrap { animation: none; opacity: 1; transform: none; }
  }

  /* CTA — 52px minimum */
  .btn-primary {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 52px;
    padding: 0 var(--sp-lg);
    background: var(--saffron-gold);
    color: var(--dhaka-charcoal);
    font-family: 'SolaimanLipi', sans-serif;
    font-size: var(--text-body);
    font-weight: 700;
    line-height: var(--lh-body);
    border-radius: 4px;
    text-decoration: none;
    transition: transform var(--dur-fast) var(--ease-expo),
                box-shadow var(--dur-fast) var(--ease-expo);
  }
  .btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 24px rgba(255,153,51,0.4);
  }
</style>
```

---

## 💎 GLASSMORPHISM CARD PATTERN

```astro
---
// TestimonialCard.astro
interface Props {
  victimId: string;   // ভিকটিম-০১ format — see content-ethics.md
  university: string; // General only, no dept/year
  quote: string;      // Pre-anonymized, consent-verified
  outcome: string;    // মামলায় জয় | ক্ষতিপূরণ পুনরুদ্ধার
}
const { victimId, university, quote, outcome } = Astro.props;
---

<article class="glass-card" lang="bn">
  <div class="glass-card__id">{victimId}</div>
  <blockquote class="bn-body glass-card__quote">
    "{quote}"
  </blockquote>
  <footer class="glass-card__meta">
    <span class="university">{university}</span>
    <span class="outcome bn-data">{outcome}</span>
  </footer>
</article>

<style>
  .glass-card {
    background: var(--glass-bg);
    border: 1px solid var(--glass-border);
    backdrop-filter: var(--glass-blur);
    -webkit-backdrop-filter: var(--glass-blur);
    border-radius: 16px;
    padding: var(--sp-lg);
    transition: transform var(--dur-med) var(--ease-expo),
                box-shadow var(--dur-med) var(--ease-expo);
  }
  .glass-card:hover {
    transform: translateY(-4px);
    box-shadow: var(--shadow-hover);
  }
  .glass-card__id {
    font-family: 'Nikosh', monospace;
    font-size: var(--text-sm);
    color: var(--saffron-gold);
    margin-bottom: var(--sp-sm);
  }
  .glass-card__quote {
    border-right: 3px solid var(--saffron-gold); /* RTL-adjacent right anchor */
    padding-right: var(--sp-sm);
    margin-bottom: var(--sp-md);
    color: var(--text-on-dark);
  }
</style>
```

---

## 📱 MOBILE-FIRST RESPONSIVE RULES

```css
/* Base: 320–639px — thumb zone priority */
.container {
  width: 100%; max-width: 1440px;
  margin: 0 auto;
  padding: 0 var(--sp-md);
}

/* CTAs sticky at bottom on mobile — BD thumb zone */
.hero__ctas {
  position: sticky;
  bottom: max(var(--sp-md), env(safe-area-inset-bottom));
}
@media (min-width: 640px)  { .hero__ctas { position: static; } }
@media (min-width: 640px)  { .container { padding: 0 var(--sp-lg); } }
@media (min-width: 1024px) { .container { padding: 0 var(--sp-xl); } }

/* Prevent horizontal scroll — non-negotiable */
html, body { overflow-x: hidden; max-width: 100vw; }

/* Section rhythm */
.section-pad { padding-block: var(--sp-2xl); }
```

---

## 🌐 BANGLA SEO + STRUCTURED DATA

```astro
---
// BaseLayout.astro — head section
---
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>অন্তর্গ্রহ আলো ধাকা | ন্যায় সহায়তা কেন্দ্র</title>
  <meta name="description" content="ধর্ষণ, হয়রানি ও স্ক্যামের শিকারদের জন্য বিনামূল্যে আইনি সহায়তা। ক্যাম্পাস অ্যাম্বাসেডর প্রোগ্রাম।" />
  <meta property="og:locale" content="bn_BD" />
  <meta property="og:locale:alternate" content="en_BD" />
  <link rel="alternate" hreflang="bn" href="https://example.com/" />
  <link rel="alternate" hreflang="en" href="https://example.com/en/" />

  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "NGO",
    "name": "অন্তর্গ্রহ আলো ধাকা",
    "alternateName": "Antigravity Alo Dhaka",
    "url": "https://example.com",
    "inLanguage": ["bn", "en"],
    "areaServed": { "@type": "Country", "name": "Bangladesh" },
    "serviceType": ["Legal Aid", "Counseling", "Awareness"],
    "foundingLocation": { "@type": "City", "name": "ঢাকা" }
  }
  </script>
</head>
```

---

## 🚫 ANTI-AI-SLOP ENFORCEMENT

```
ABSOLUTE BANS — Zero tolerance:
✗ font-family: Inter / Roboto / Arial / system-ui / Space Grotesk
✗ background: linear-gradient(purple, blue) — any gradient with purple/blue
✗ border-radius: 8px on every single element (vary: 4px / 12px / 16px / 9999px)
✗ box-shadow: 0 4px 6px rgba(0,0,0,0.1) everywhere — use --shadow-card token
✗ Carousel auto-advance without pause on hover/focus
✗ Hamburger menu on mobile — use icon-link nav or bottom tab bar
✗ Hero background: pure white #fff or near-white #f5f5f5
✗ Text color: pure black #000000 — use --text-primary (#0F1923)
✗ Fixed px font sizes — use clamp() always
✗ Animations without @media (prefers-reduced-motion: reduce) check
✗ Bengali placeholder text in Romanized form

REQUIRED for every build:
✓ SolaimanLipi loaded from lipighor.com (check Network tab before shipping)
✓ At least one signature design moment per page
✓ Mobile 375px verified before touching desktop breakpoints
✓ Bangla text in all SEO meta tags
✓ 52px minimum for primary CTAs — measure, don't estimate
✓ Color contrast WCAG AA (4.5:1) — teal on ivory, gold on charcoal
✓ prefers-reduced-motion respected in EVERY animation
✓ All images: loading="lazy" + meaningful Bangla alt text
✓ lang="bn" attribute on every Bengali-content element
✓ font-feature-settings: 'liga' 1, 'calt' 1 on all Bengali text
```

---

## ✅ PRE-DELIVERY CHECKLIST
### Run Before Shipping Any Output

```
BANGLA SCRIPT:
[ ] SolaimanLipi loads from lipighor.com (Network tab: 200 OK, ~40KB woff2 subset)
[ ] Matra / কার rendering correct at all font sizes
[ ] font-feature-settings: 'liga' 1, 'calt' 1 applied to all Bengali text
[ ] line-height: 1.7 minimum on body, 1.2 minimum on display text
[ ] Bijoy-ANSI fallback active for legacy devices (if enterprise/NGO project)
[ ] No Latin font proportions applied to Bengali glyphs

MOBILE (375px baseline — BD device standard):
[ ] CTA buttons ≥ 52px touch targets
[ ] No horizontal scroll at 320px
[ ] Bottom navigation clears device home indicator
[ ] Bengali text wraps naturally — no orphaned characters

PERFORMANCE (GP 4G benchmark: 18 Mbps / 45ms):
[ ] LCP < 2.0s
[ ] SolaimanLipi subset: Bengali Unicode only (~40KB vs 120KB full)
[ ] All images: WebP + loading="lazy"
[ ] GSAP loaded deferred — not render-blocking
[ ] Lighthouse Performance ≥ 90

ACCESSIBILITY:
[ ] Color contrast 4.5:1 (teal+ivory ✓, gold+charcoal ✓)
[ ] All CTAs: Bangla aria-label attributes
[ ] Carousel: keyboard navigable (arrow keys)
[ ] prefers-reduced-motion respected in all animations
[ ] Heading hierarchy: sequential h1→h6

DESIGN QUALITY:
[ ] One signature design moment identified and implemented
[ ] Zero Inter / Roboto / Space Grotesk anywhere
[ ] Zero purple-blue gradients
[ ] Dark mode verified (data-theme="dark")
[ ] Dhaka skyline SVG renders subtly — texture, not distraction
[ ] Bento grid or justified layout — not identical card grid

SEO:
[ ] Bangla meta title + description
[ ] og:locale = bn_BD
[ ] NGO / Organization structured data present
[ ] hreflang bn / en set

CONTENT ETHICS (justice/NGO projects):
[ ] No real names in public display
[ ] Victim IDs in ভিকটিম-০১ format
[ ] Trauma-informed Bangla copy applied (see references/content-ethics.md)
[ ] Consent flags present in reporting forms
```

---

## 📚 REFERENCE FILES
### Load Only When Needed

| File | Contents | When to Load |
|------|----------|--------------|
| `references/bangla-typography-anatomy.md` | মাত্রা, কার, হসন্ত rendering rules; viewport scale; conjunct specs | When building new typography components or debugging script rendering |
| `references/bd-isp-performance.md` | GP/Robi/Airtel BD latency data; font subsetting commands; CDN config; Core Web Vitals targets | When optimizing font loading, setting up CDN, or hitting LCP targets |
| `references/bijoy-fallback.md` | Bijoy-ANSI detection heuristic; bijoy2unicode npm; enterprise CSS fallback stack | When building for government intranet, NGO legacy systems, or Windows 7 deployments |
| `references/content-ethics.md` | Victim anonymization schema; forbidden PII fields; trauma-informed copy guide; consent form patterns | When building justice platforms, victim testimonial sections, or survivor story components |
| `references/examples.md` | 15 before/after code breakdowns; common anti-patterns with fixes; real component walkthroughs | When learning the system, debugging broken output, or explaining decisions to a team |

---

*Built for Antigravity AI · Claude Code · Dhaka, Bangladesh · 2026*
*আমরা একসাথে ন্যায় প্রতিষ্ঠা করব।*
