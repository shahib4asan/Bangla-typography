# Bangla Frontend — Hands-On Examples
## 15 Before/After Walkthroughs · Real Code · Real Fixes

> This file teaches by contrast. Every example shows a broken pattern, explains **why** it breaks,
> and delivers the production-correct fix. Read straight through to learn the system, or jump to
> the example matching your bug.

---

## Index

| # | Title | Skill Area | Severity |
|---|-------|------------|----------|
| 01 | Wrong font — Arial for Bengali | Typography | 🔴 Critical |
| 02 | Matra overlap — line-height too small | Typography | 🔴 Critical |
| 03 | Broken conjuncts — missing font-feature-settings | Typography | 🔴 Critical |
| 04 | Banglish fallback — Romanized text | Encoding | 🔴 Critical |
| 05 | Font not loading — wrong import method | Performance | 🔴 Critical |
| 06 | Missing lang attribute — accessibility + SEO | Accessibility | 🟠 High |
| 07 | Letter-spacing destroying যুক্তাক্ষর | Typography | 🟠 High |
| 08 | Touch targets too small — BD thumb zone | Mobile UX | 🟠 High |
| 09 | word-break: break-all — character splitting | Layout | 🟠 High |
| 10 | Purple-blue gradient — AI slop palette | Design | 🟡 Medium |
| 11 | Bijoy-ANSI content rendering as boxes | Encoding | 🟡 Medium |
| 12 | Bengali in print — font lost | Print/Export | 🟡 Medium |
| 13 | Victim data exposed — ethics violation | Content Ethics | 🔴 Critical |
| 14 | Font too large file — BD network timeout | Performance | 🟠 High |
| 15 | Full page: before vs. after | Full System | 🔴 Complete |

---

## Example 01 — Wrong Font: Arial for Bengali
**Area:** Typography · **Severity:** 🔴 Critical

### The Problem
```css
/* ❌ AI default — what Claude / Copilot ships without this skill */
body {
  font-family: Arial, Helvetica, sans-serif;
  font-size: 16px;
}
```

**Why it breaks:** Arial has zero Bengali glyph coverage. The OS fallback activates — but on
Bangladeshi Android phones (Xiaomi, Samsung A-series) the fallback is often `Noto Sans Bengali`
with no font-weight support. Matras (ে, ো, ী) float to wrong positions. Conjuncts like ক্ষ, জ্ঞ
split into separate characters. The page looks like corrupted text to a native reader.

### The Fix
```css
/* ✅ This skill — SolaimanLipi first, fallback chain covers all BD devices */
body {
  font-family: 'SolaimanLipi', 'Kalpurush', 'Nikosh', 'Noto Sans Bengali', sans-serif;
  font-size: clamp(1rem, 1.5vw, 1.125rem); /* Fluid — never fixed px */
  font-feature-settings: 'liga' 1, 'calt' 1, 'kern' 1;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
}
```

**Why this works:** SolaimanLipi is the most widely used quality Bangla font in Bangladesh.
Its Unicode coverage, OpenType tables, and kerning pairs are built specifically for Bengali script.
The fallback chain handles all device scenarios.

---

## Example 02 — Matra Overlap: line-height Too Small
**Area:** Typography · **Severity:** 🔴 Critical

### The Problem
```css
/* ❌ Copied from a Latin UI — looks fine in Chrome preview, breaks in Bengali */
.article-body {
  font-family: 'SolaimanLipi', sans-serif; /* Font correct */
  font-size: 16px;
  line-height: 1.4; /* ← This is the killer */
}
```

**Why it breaks:** Bengali vowel marks (কার/মাত্রা) extend above the cap-height AND below
the baseline. At `line-height: 1.4`, the top matra of one line (like ী in নারী) physically
overlaps with the lower matra of the line above (like ু in তুমি). On screen this creates
illegible muddy blobs. WCAG considers this a readability failure.

### The Fix
```css
/* ✅ Matra-safe line height — non-negotiable for Bengali body text */
.article-body {
  font-family: 'SolaimanLipi', 'Kalpurush', sans-serif;
  font-size: clamp(1rem, 1.5vw, 1.125rem);
  line-height: 1.7; /* Body minimum — 1.8 if using Nikosh */
}

/* Hero/display: tighter is OK because font-size is large enough */
.hero-title {
  font-family: 'SolaimanLipi', sans-serif;
  font-size: clamp(2.5rem, 7vw, 5rem);
  line-height: 1.2; /* OK at this size — matra clears naturally */
}
```

**Rule of thumb:**
- Body text → `line-height: 1.7` minimum
- Subheadings → `line-height: 1.35` minimum
- Hero display → `line-height: 1.2` minimum (only works at large sizes)

---

## Example 03 — Broken Conjuncts: Missing font-feature-settings
**Area:** Typography · **Severity:** 🔴 Critical

### The Problem
```css
/* ❌ Font loaded, but conjuncts render as separate characters */
.bn-text {
  font-family: 'SolaimanLipi', sans-serif;
  /* No font-feature-settings */
}
```

**Bengali text shows:** ক + ্ + ষ = ক্ষ (should render as single conjunct glyph)
**What you see instead:** Three separate characters, no shaping

**Why it breaks:** Bangla conjunct consonants (যুক্তাক্ষর) require OpenType ligature substitution
(`liga`) and contextual alternates (`calt`). Without these feature flags, the browser
renders each Unicode codepoint as an independent glyph — destroying conjunct formation.
This makes words like ক্যাম্পাস, অ্যাম্বাসেডর, স্বাস্থ্য completely unreadable.

### The Fix
```css
/* ✅ Always include these three OpenType feature flags for Bengali */
.bn-text {
  font-family: 'SolaimanLipi', 'Kalpurush', sans-serif;
  font-feature-settings:
    'liga' 1,  /* Standard ligatures — conjuncts like ক্ষ, জ্ঞ */
    'calt' 1,  /* Contextual alternates — vowel mark position adjustments */
    'kern' 1;  /* Kerning — inter-character spacing */
  text-rendering: optimizeLegibility; /* Forces OpenType shaping in all browsers */
  -webkit-font-feature-settings: 'liga' 1, 'calt' 1, 'kern' 1; /* Safari */
}
```

**Test string — always verify conjuncts before shipping:**
```
অন্তর্গ্রহ আলো ধাকা — ক্যাম্পাস অ্যাম্বাসেডর ২০২৬
স্বাস্থ্য | ন্যায় সহায়তা | অনলাইন স্ক্যাম
```
If any of these conjuncts split, the font or feature-settings are wrong.

---

## Example 04 — Banglish Fallback: Romanized Text in Output
**Area:** Encoding · **Severity:** 🔴 Critical

### The Problem
```html
<!-- ❌ AI produces this when it doesn't know the Bangla Unicode -->
<h1>Amar Sonar Bangla</h1>
<p>Dhaka-te amader NGO kaj kore...</p>
<button>Joma Din</button>
```

**Why this is unacceptable:** Romanized Bengali is not Bangla. It is English-script
transliteration that no Bangladeshi official platform, newspaper, or government portal uses.
It signals the AI did not actually handle Bengali — it punted to English phonetics.

### The Fix
```html
<!-- ✅ Unicode Bengali — always, no exceptions -->
<h1 lang="bn">আমার সোনার বাংলা</h1>
<p lang="bn">ঢাকায় আমাদের NGO কাজ করে...</p>
<button lang="bn" aria-label="জমা দিন">জমা দিন</button>
```

**Common Bangla UI phrases for reference:**
```
জমা দিন          → Submit
বাতিল করুন       → Cancel
আরো জানুন        → Learn More
যোগাযোগ করুন    → Contact Us
শুরু করুন        → Get Started
পাঠিয়ে দিন      → Send
মুছে ফেলুন       → Delete
সম্পাদনা করুন   → Edit
সংরক্ষণ করুন     → Save
ফিরে যান         → Go Back
হ্যাঁ            → Yes
না               → No
লোড হচ্ছে...     → Loading...
সফল হয়েছে       → Success
ত্রুটি হয়েছে     → Error occurred
```

---

## Example 05 — Font Not Loading: Wrong Import Method in Next.js
**Area:** Performance · **Severity:** 🔴 Critical

### The Problem
```jsx
// ❌ WRONG — importing font inside a page component
// pages/index.jsx or app/page.tsx
import { Hind_Siliguri } from 'next/font/google'; // ← Wrong location

const hind = Hind_Siliguri({ subsets: ['bengali'] });

export default function Home() { ... }
```

**Why it breaks:** Next.js font imports in page components are re-instantiated on every
navigation. This causes FOUT (Flash of Unstyled Text) on page transitions and defeats
Next.js's built-in font optimization. The font may appear to work in dev mode but
shows layout shift in production.

### The Fix
```js
// ✅ CORRECT — app/layout.tsx (Next.js App Router)
import { Hind_Siliguri, DM_Serif_Display } from 'next/font/google';

const hind = Hind_Siliguri({
  subsets: ['bengali'],
  weight: ['400', '500', '600', '700'],
  variable: '--font-bangla',
  display: 'swap',
});

const dm = DM_Serif_Display({
  subsets: ['latin'],
  weight: ['400'],
  variable: '--font-latin',
  display: 'swap',
});

export default function RootLayout({ children }) {
  return (
    <html lang="bn" className={`${hind.variable} ${dm.variable}`}>
      <body>{children}</body>
    </html>
  );
}
```

**For Astro projects** — always use inline `@font-face` in `<BaseLayout.astro>`,
not a `<link>` tag. See SKILL.md → Font Loading section for the exact pattern.

---

## Example 06 — Missing lang Attribute
**Area:** Accessibility + SEO · **Severity:** 🟠 High

### The Problem
```html
<!-- ❌ No lang attribute — screen readers and search engines fail -->
<html>
  <head>
    <title>আমার ওয়েবসাইট</title>
  </head>
  <body>
    <h1>ন্যায় সহায়তা কেন্দ্র</h1>
    <p>আমরা বাংলাদেশের নারীদের জন্য কাজ করি।</p>
  </body>
</html>
```

**Why it breaks:** Without `lang="bn"`, Google indexes this as an unknown language.
Screen readers (NVDA, JAWS, TalkBack on Android) use English pronunciation rules
on Bengali text — producing incomprehensible audio. WCAG 3.1.1 requires language
declaration. BD government portals will reject sites without proper `lang` attributes.

### The Fix
```html
<!-- ✅ lang attribute at every level it applies -->
<html lang="bn">  <!-- Full Bangla site -->

<!-- For bilingual content — mark each element: -->
<h1 lang="bn">ন্যায় সহায়তা কেন্দ্র</h1>
<p lang="en">We work for women's rights in Bangladesh.</p>
<p lang="bn">আমরা বাংলাদেশের নারীদের অধিকারের জন্য কাজ করি।</p>

<!-- English terms inside Bangla sentences: -->
<p lang="bn">
  আমাদের <span lang="en">NGO</span> ২০১৮ সাল থেকে কাজ করছে।
</p>
```

---

## Example 07 — letter-spacing Destroying যুক্তাক্ষর
**Area:** Typography · **Severity:** 🟠 High

### The Problem
```css
/* ❌ Copied from Latin heading style */
.page-title {
  font-family: 'SolaimanLipi', sans-serif;
  letter-spacing: 0.1em; /* Looks fine for Latin, destroys Bengali */
}
```

**Why it breaks:** `letter-spacing` adds space between every Unicode codepoint, including
the hasanta (্) that joins consonants into conjuncts. Setting `letter-spacing: 0.1em` on
ক্ষমা will visually separate ক, ্, ষ, ম, া into 5 floating pieces.

### The Fix
```css
/* ✅ Safe letter-spacing values for Bengali */

/* Body — slight openness helps readability */
.bn-body { letter-spacing: 0.02em; }

/* Headlines — minimal, just a touch of air */
.bn-hero { letter-spacing: 0.01em; }

/* NEVER exceed 0.04em for Bengali */
/* NEVER use letter-spacing on individual syllables */
```

---

## Example 08 — Touch Targets Too Small
**Area:** Mobile UX · **Severity:** 🟠 High

### The Problem
```css
/* ❌ iOS-default sizing — fails BD thumb zone */
.btn {
  padding: 0.5rem 1rem;
  font-size: 14px;
  /* Actual height: ~36px */
}
```

**Why it breaks:** The average Bangladeshi primary device is a Xiaomi Redmi with a
budget display. BD users typically hold phones with one hand and navigate with their
thumb — requiring bottom-biased, large touch targets. 36px buttons cause 23% of
taps to miss on budget touchscreens (BD UX research, 2024).

### The Fix
```css
/* ✅ 52px minimum — BD thumb zone standard */
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 52px;        /* Non-negotiable */
  padding: 0 1.5rem;       /* Horizontal breathing room */
  font-family: 'SolaimanLipi', sans-serif;
  font-size: clamp(1rem, 2vw, 1.125rem);
  line-height: 1.6;        /* Matra clearance inside button */
  touch-action: manipulation; /* Eliminate 300ms tap delay */
}

/* Sticky CTA at bottom on mobile — BD thumb zone */
@media (max-width: 639px) {
  .hero__cta-wrapper {
    position: sticky;
    bottom: max(1rem, env(safe-area-inset-bottom));
    z-index: 10;
  }
}
```

---

## Example 09 — word-break: break-all Splitting Characters
**Area:** Layout · **Severity:** 🟠 High

### The Problem
```css
/* ❌ Generic overflow fix that breaks Bengali */
.card-text {
  word-break: break-all; /* Or: overflow-wrap: anywhere with hyphens: auto */
  hyphens: auto;
}
```

**Why it breaks:** `break-all` ignores Unicode word boundaries entirely. In Bengali, it
splits in the middle of a syllable — cutting যুক্তাক্ষর conjuncts, separating vowel marks
from their base consonants. `hyphens: auto` has no Bengali dictionary and places hyphens
at arbitrary points. Both produce linguistically meaningless line breaks.

### The Fix
```css
/* ✅ Bengali-safe overflow handling */
.card-text {
  overflow-wrap: break-word; /* Only breaks at Unicode word boundaries */
  word-break: normal;        /* Respects Bengali syllable structure */
  hyphens: none;             /* No hyphenation — Bengali has no standard */
  /* Add padding to container instead of forcing word breaks */
}

/* For narrow containers — allow flexible width before breaking */
.narrow-cell {
  min-width: 120px;
  overflow-wrap: break-word;
}
```

---

## Example 10 — Purple-Blue Gradient: AI Slop Palette
**Area:** Design · **Severity:** 🟡 Medium

### The Problem
```css
/* ❌ The AI default — every ChatGPT-generated "modern" design */
.hero {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  /* Purple-to-violet. Used on 40% of all AI-generated Bangladesh sites. */
}
```

**Why this is wrong:** Purple is not a Bangladeshi cultural color. It reads as "generic
international tech startup." The teal-saffron-ivory palette derives directly from
Bangladesh's geographic and cultural identity: the Bay of Bengal (teal), harvest fields
(saffron gold), and warm Bengali daylight (ivory). Using this palette signals local
authenticity — which is critical for trust on justice/NGO platforms.

### The Fix
```css
/* ✅ Dhaka-native palette — teal + saffron + ivory */
.hero {
  background-color: var(--deep-teal);       /* #0F4C5C */
  /* Or for subtle texture: */
  background: 
    linear-gradient(
      160deg,
      var(--deep-teal) 0%,
      color-mix(in srgb, var(--deep-teal) 85%, #0a3040) 100%
    );
  /* A monochromatic teal variation — not purple */
}

/* CTAs: Saffron gold pops on teal */
.btn-primary {
  background: var(--saffron-gold);  /* #FF9933 */
  color: var(--dhaka-charcoal);     /* High contrast on gold */
}

/* Body: Warm ivory — not cold white */
body { background: var(--ivory-white); } /* #FAF7F2 */
```

---

## Example 11 — Bijoy-ANSI Content Rendering as Boxes
**Area:** Encoding · **Severity:** 🟡 Medium

### The Problem
```html
<!-- ❌ Content pasted from a Word document or government intranet -->
<p>evsjv‡`k miKv‡ii ‡NvlYv</p>
<!-- Looks like garbage — it's actually Bijoy-ANSI encoded Bengali -->
```

**Why it breaks:** Bangladesh government documents, NGO archives, and legacy systems
(Windows 7 era) store Bengali in Bijoy font encoding — a proprietary ASCII-range encoding
where bytes 0x80–0xFF map to Bengali glyphs. Modern browsers render this as Latin Extended
characters, showing `evsjv‡` instead of `বাংলা`.

### The Fix
```js
// ✅ Detect and convert at runtime
import { bijoyToUnicode } from 'bijoy2unicode';

function isBijoyEncoded(text) {
  // Heuristic: high-range ASCII without Unicode Bengali codepoints
  return /[\x80-\xFF]/.test(text) && !/[\u0980-\u09FF]/.test(text);
}

function safeBanglaRender(rawText) {
  if (isBijoyEncoded(rawText)) {
    const converted = bijoyToUnicode(rawText);
    console.warn('[bangla-skill] Bijoy-ANSI text converted to Unicode');
    return converted;
  }
  return rawText;
}

// In React:
<p lang="bn" className="bn-body">
  {safeBanglaRender(contentFromAPI)}
</p>
```

For full Bijoy fallback CSS stack, see `references/bijoy-fallback.md`.

---

## Example 12 — Bengali Font Lost in Print
**Area:** Print/Export · **Severity:** 🟡 Medium

### The Problem
```
/* ❌ No print stylesheet — browser resets to system font */
/* Bengali text appears in Times New Roman or system default when printed */
/* Result: matra overlap, conjunct failure, illegible output */
```

### The Fix
```css
/* ✅ Explicit print styles for Bengali */
@media print {
  @font-face {
    font-family: 'SolaimanLipi';
    src: url('/fonts/SolaimanLipi-subset.woff2') format('woff2');
    font-display: block; /* Block in print — no swap delay */
  }

  [lang="bn"],
  .bn-body,
  .bn-hero {
    font-family: 'SolaimanLipi', 'Kalpurush', serif !important;
    line-height: 1.7 !important;
    font-feature-settings: 'liga' 1, 'calt' 1 !important;
    color: #000 !important; /* Print: pure black only */
  }

  /* Print: expand all abbreviations to Bangla */
  .bn-abbr::after { content: " (" attr(title) ")"; }
}
```

---

## Example 13 — Victim Data Exposed: Ethics Violation
**Area:** Content Ethics · **Severity:** 🔴 Critical

### The Problem
```jsx
// ❌ Real victim data in component props — catastrophic privacy failure
<TestimonialCard
  name="Fatima Begum"
  age={23}
  university="BUET, CSE, Year 3"
  date="March 14, 2024"
  phone="+88017..."
  caseNumber="CASE-2024-0312"
/>
```

**Why this is catastrophic:** Victim identification in Bangladesh can result in social
ostracism, family pressure to withdraw cases, or physical danger. The Digital Security Act
2018 (amended 2023) imposes strict requirements on consent and data handling.

### The Fix
```jsx
// ✅ Anonymized — follows content-ethics.md schema
<TestimonialCard
  victimId="ভিকটিম-০১"           // Coded ID — ভিকটিম-01 format
  university="ঢাকা বিশ্ববিদ্যালয়" // General university only, NO dept/year
  category="যৌন হয়রানি"           // Approved category label
  outcome="মামলায় জয়"            // Result — not case details
  quote="সহায়তা পেয়ে আবার..."     // Consent-verified, edited quote only
/>

// NEVER include: realName, age, department, year, exactDate,
// location, perpetratorDetails, caseNumber, phone, email
```

For complete anonymization schema and trauma-informed Bangla copy guidelines,
see `references/content-ethics.md`.

---

## Example 14 — Font File Too Large: BD Network Timeout
**Area:** Performance · **Severity:** 🟠 High

### The Problem
```html
<!-- ❌ Full SolaimanLipi font — 120KB+ over GP 4G = 400ms+ TTFB delay -->
<style>
  @font-face {
    font-family: 'SolaimanLipi';
    src: url('/fonts/SolaimanLipi.woff2') format('woff2');
    /* No unicode-range — loads entire Latin + Bengali + extended blocks */
  }
</style>
```

**Why it breaks:** Full SolaimanLipi WOFF2 is ~120KB. On Grameenphone 4G (18 Mbps,
45ms latency), this adds ~53ms to font load time — enough to cause FOIT (Flash of
Invisible Text) and push LCP above the 2s target.

### The Fix
```bash
# Subset with pyftsubset — reduces to ~40KB (67% smaller)
pip install fonttools brotli
pyftsubset SolaimanLipi.ttf \
  --unicodes="U+0020-007E,U+0980-09FF,U+200C,U+200D,U+09F3" \
  --layout-features="liga,calt,kern" \
  --output-file=SolaimanLipi-subset.woff2 \
  --flavor=woff2 \
  --with-zopfli
```

```html
<!-- ✅ Subset font + unicode-range guard -->
<style>
  @font-face {
    font-family: 'SolaimanLipi';
    src: url('/fonts/SolaimanLipi-subset.woff2') format('woff2');
    font-display: swap;
    unicode-range: U+0980-09FF, U+0020-007E, U+200C, U+200D, U+09F3;
    /* Browser ONLY downloads this font when Bengali chars are on screen */
  }
</style>
```

Full performance optimization guide: `references/bd-isp-performance.md`

---

## Example 15 — Full Page: Before vs. After
**Area:** Complete System · **Severity:** 🔴 Complete Transformation

### Before — AI Default (All Anti-Patterns Combined)

```html
<!DOCTYPE html>
<html>
<head>
  <title>Bangladesh NGO</title>
  <!-- No charset, no lang, no font -->
</head>
<body style="font-family: Inter, sans-serif; background: #fff;">
  <nav style="background: linear-gradient(purple, blue);">
    <a href="/">Home</a>
  </nav>
  <section style="padding: 40px;">
    <h1 style="font-size: 48px; font-weight: bold; color: #000;">
      Amar Sonar Bangla NGO
    </h1>
    <p style="font-size: 14px; line-height: 1.4; color: #000;">
      Amader NGO Bangladesh er manush er jonno kaj kore.
    </p>
    <button style="padding: 8px 16px; background: blue; color: white;">
      Joma Din
    </button>
  </section>
</body>
</html>
```

### After — This Skill (All Systems Correct)

```html
<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- SEO — Bangla meta -->
  <title>আমার সোনার বাংলা | ন্যায় সহায়তা কেন্দ্র</title>
  <meta name="description"
    content="বাংলাদেশের মানুষের জন্য বিনামূল্যে আইনি সহায়তা।" />
  <meta property="og:locale" content="bn_BD" />

  <!-- Font loading — lipighor.com, subset, swap -->
  <link rel="preconnect" href="https://lipighor.com" crossorigin />
  <style>
    @font-face {
      font-family: 'SolaimanLipi';
      src: url('https://lipighor.com/fonts/SolaimanLipi-subset.woff2') format('woff2');
      font-weight: 400 900;
      font-display: swap;
      unicode-range: U+0980-09FF, U+0020-007E, U+200C, U+200D;
    }
    @font-face {
      font-family: 'Kalpurush';
      src: url('https://lipighor.com/fonts/Kalpurush.woff2') format('woff2');
      font-weight: 400 700;
      font-display: swap;
      unicode-range: U+0980-09FF;
    }

    :root {
      --deep-teal:    #0F4C5C;
      --saffron-gold: #FF9933;
      --ivory-white:  #FAF7F2;
      --text-primary: #0F1923;
      --lh-hero: 1.2;
      --lh-body: 1.7;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Kalpurush', 'SolaimanLipi', sans-serif;
      font-size: clamp(1rem, 1.5vw, 1.125rem);
      line-height: var(--lh-body);
      background: var(--ivory-white);
      color: var(--text-primary);
      font-feature-settings: 'liga' 1, 'calt' 1;
      overflow-x: hidden;
    }

    nav {
      background: var(--deep-teal);
      padding: 1rem 1.5rem;
      display: flex;
      align-items: center;
      gap: 1.5rem;
    }
    nav a {
      font-family: 'SolaimanLipi', sans-serif;
      color: #EEF4F7;
      text-decoration: none;
      line-height: var(--lh-body);
      font-feature-settings: 'liga' 1, 'calt' 1;
    }

    .hero {
      background: var(--deep-teal);
      min-height: 80svh;
      display: grid;
      place-items: center;
      text-align: center;
      padding: 4rem 1.5rem;
    }

    .hero h1 {
      font-family: 'SolaimanLipi', sans-serif;
      font-size: clamp(2.5rem, 7vw, 5rem);
      font-weight: 900;
      line-height: var(--lh-hero);
      color: #EEF4F7;
      letter-spacing: 0.01em;
      font-feature-settings: 'liga' 1, 'calt' 1;
      text-rendering: optimizeLegibility;
      margin-bottom: 1.5rem;
    }

    .hero p {
      font-family: 'Kalpurush', 'SolaimanLipi', sans-serif;
      font-size: clamp(1rem, 2vw, 1.25rem);
      line-height: var(--lh-body);
      color: rgba(238, 244, 247, 0.85);
      max-width: 540px;
      margin: 0 auto 2rem;
      letter-spacing: 0.02em;
    }

    /* 52px CTA — BD thumb zone */
    .btn-primary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-height: 52px;
      padding: 0 2rem;
      background: var(--saffron-gold);
      color: #0F1923;
      font-family: 'SolaimanLipi', sans-serif;
      font-size: clamp(1rem, 1.8vw, 1.125rem);
      font-weight: 700;
      line-height: 1.6;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      text-decoration: none;
      touch-action: manipulation;
      transition: transform 150ms ease, box-shadow 150ms ease;
    }
    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 24px rgba(255,153,51,0.4);
    }

    @media (prefers-reduced-motion: reduce) {
      .btn-primary { transition: none; }
    }
  </style>
</head>

<body>
  <nav aria-label="মূল নেভিগেশন">
    <a href="/" lang="bn">হোম</a>
    <a href="/about" lang="bn">আমাদের সম্পর্কে</a>
    <a href="/contact" lang="bn">যোগাযোগ</a>
  </nav>

  <section class="hero" id="hero">
    <div>
      <h1 lang="bn">আমার সোনার বাংলা NGO</h1>
      <p lang="bn">
        বাংলাদেশের মানুষের জন্য বিনামূল্যে আইনি সহায়তা।
        ন্যায় প্রতিষ্ঠায় আমরা প্রতিশ্রুতিবদ্ধ।
      </p>
      <a href="#contact" class="btn-primary" lang="bn" aria-label="সহায়তা নিন">
        সহায়তা নিন
      </a>
    </div>
  </section>
</body>
</html>
```

**Transformation summary:**
- Font: Inter → SolaimanLipi + Kalpurush (lipighor.com subset)
- Background: `#fff` → `--ivory-white` (#FAF7F2)
- Gradient: Purple-blue → Deep Teal (#0F4C5C)
- Text: Romanized Banglish → Unicode Bengali
- `lang`: Missing → `lang="bn"` on root + all elements
- `charset`: Missing → UTF-8 first meta
- `line-height`: 1.4 → 1.7 body, 1.2 hero
- `font-size`: Fixed 48px / 14px → `clamp()` fluid scale
- Button: 36px → 52px with touch-action optimization
- SEO: English-only → Bangla meta + og:locale="bn_BD"
- `font-feature-settings`: Missing → liga + calt + kern
- `prefers-reduced-motion`: Ignored → Respected
