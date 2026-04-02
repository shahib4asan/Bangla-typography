[![Bangla Typography — Frontend Skill for Claude](./poster.png)](README.md)

# 🇧🇩 bangla-typography-skill

A Claude Code / Antigravity skill that transforms any AI coding agent into a Dhaka-native frontend engineer. Authentic SolaimanLipi rendering. Matra-safe typography. Bangladesh mobile-first by default.

**Works with:** Claude Code, Antigravity, Cursor, Windsurf, and any AI coding agent that supports skill files.

---

## 🚀 Installation

### RECOMMENDED — Claude.ai (browser)

1. Download this repo as a ZIP
2. Go to **claude.ai → Sidebar → Customize → Skills → Upload a Skill**

### OR — Clone directly into Claude Code skills directory

```bash
# macOS / Linux
mkdir -p ~/.claude/skills
git clone https://github.com/YOUR_USERNAME/bangla-typography-skill.git \
  ~/.claude/skills/bangla-typography-skill
```

```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills"
git clone https://github.com/YOUR_USERNAME/bangla-typography-skill.git `
  "$env:USERPROFILE\.claude\skills\bangla-typography-skill"
```

### Antigravity

1. Download this repo as a ZIP
2. Go to **Antigravity → Settings → Customizations → Skill Custom Paths → Add**
3. Point it to the extracted folder

---

## 🔥 The Problem This Solves

Every time an AI agent builds a "Bangla website," it ships the same broken stack:

> AI generates Inter font → matras float → line-height clips conjuncts → 44px buttons miss thumbs → no `lang="bn"` → broken SEO → client rejects

That's a full rebuild. This skill prevents it at the source.

### The key insight

> "Bangla typography is not a font swap. It's a rendering system. Get the system wrong and no font saves you."

Most AI agents treat Bangla as a language setting. This skill treats it as a **script engineering problem**.

---

## 🎯 Usage

In Claude Code, invoke the skill naturally:

```
/bangla-typography-skill  একটি justice platform hero section বানাও
```

```
/bangla-typography-skill  Build a bilingual NGO landing page: Bangla headings, English body
```

```
/bangla-typography-skill  Fix my Bangla text — conjuncts are broken, matras overlapping
```

In Antigravity, just describe the outcome:

```
Build the full campus ambassador portal for অন্তর্গ্রহ আলো ঢাকা. Hero with SolaimanLipi 
stagger, testimonial carousel, 5-step process timeline, mobile-first 375px verified.
```

```
Create a victim story anonymization component — coded IDs, no PII, trauma-informed Bangla copy.
```

---

## How It Works

The skill runs a structured pipeline on every request:

1. **Detects the build target** — NGO site, justice platform, campus portal, civic app — and routes to the right architecture silently
2. **Loads the font stack** — SolaimanLipi 900 for display, Kalpurush 400–700 for body, Nikosh 700 for data, all from `lipighor.com` CDN with WOFF2 subsets
3. **Applies script-safe typography** — `line-height: 1.7` minimum on body, OpenType shaping flags, no Arial or Inter anywhere on Bengali text
4. **Enforces the BD device matrix** — layouts verified at 375px (Xiaomi Redmi baseline), 52px touch targets, GP 4G performance budget
5. **Applies the Dhaka palette** — Teal `#0F4C5C`, Saffron `#FF9933`, Ivory `#FAF7F2` — no purple-blue gradients
6. **Runs the pre-delivery checklist** — script, mobile, performance, and design quality gates before returning any code
7. **Delivers production-ready output** — one clean component, no slop, no generic shadows, no placeholder Lorem Ipsum

---

## Full Example #1: Hero Section

### User Input
```
Build a justice NGO hero section. Dark teal background. SolaimanLipi bold headline. Saffron CTA.
```

### Generated Output
```html
<section class="hero" lang="bn">
  <h1 class="hero-title">ন্যায়ের পথে একসাথে</h1>
  <p class="hero-sub">বাংলাদেশের প্রতিটি মানুষের জন্য আইনি সহায়তা।</p>
  <a class="cta-btn" href="/apply">এখনই আবেদন করুন</a>
</section>

<style>
.hero {
  background: #0F4C5C;
  padding: clamp(4rem, 10vw, 8rem) clamp(1.5rem, 5vw, 4rem);
}
.hero-title {
  font-family: 'SolaimanLipi', 'Kalpurush', sans-serif;
  font-size: clamp(2.5rem, 7vw, 5rem);
  font-weight: 900;
  line-height: 1.2;
  color: #FAF7F2;
  font-feature-settings: 'liga' 1, 'calt' 1, 'kern' 1;
  -webkit-font-smoothing: antialiased;
}
.hero-sub {
  font-family: 'Kalpurush', sans-serif;
  font-size: clamp(1rem, 1.5vw, 1.125rem);
  line-height: 1.7;
  color: rgba(250,247,242,0.85);
}
.cta-btn {
  background: #FF9933;
  color: #0F4C5C;
  font-family: 'SolaimanLipi', sans-serif;
  font-weight: 700;
  min-height: 52px;
  padding: 0 2rem;
  border-radius: 6px;
}
</style>
```
**🎯 Target:** Justice NGO · **⚡ Stack:** HTML/CSS · **📱 Verified:** 375px · **💡 Strategy:** SolaimanLipi 900 for display authority, `line-height: 1.2` safe at hero scale (matra clamp applied above), 52px CTA for BD thumb zone, no Inter anywhere.

---

## Full Example #2: Body Typography Fix

### User Input
```
My Bangla body text has overlapping matras and broken conjuncts. Fix it.
```

### Before / After

```css
/* ❌ BROKEN — AI default */
p {
  font-family: Arial, sans-serif;
  font-size: 14px;
  line-height: 1.4;
}

/* ✅ FIXED — This skill */
p[lang="bn"] {
  font-family: 'Kalpurush', 'Nikosh', 'SolaimanLipi', sans-serif;
  font-size: clamp(1rem, 1.5vw, 1.125rem);
  line-height: 1.7;
  font-feature-settings: 'liga' 1, 'calt' 1;
  overflow-wrap: break-word;
  word-break: normal;
  hyphens: none;
  text-rendering: optimizeLegibility;
}
```
**💡 Why it was broken:** Arial has no OpenType shaping tables for Bengali conjuncts. `line-height: 1.4` clips মাত্রা descenders. `14px` fixed size fails at 320px viewport widths common on low-end BD devices.

---

<details>
<summary><h3>🚨 10 Typography Errors This Skill Fixes Automatically</h3></summary>

| # | What AI does by default | What this skill enforces |
|---|------------------------|--------------------------|
| 1 | `font-family: Inter, sans-serif` | `SolaimanLipi, Kalpurush, Nikosh` |
| 2 | `line-height: 1.4` | `line-height: 1.7` (matra-safe minimum on body) |
| 3 | No `lang="bn"` attribute | `lang="bn"` on every Bengali element |
| 4 | `font-size: 14px` fixed | `clamp(1rem, 1.5vw, 1.125rem)` fluid |
| 5 | No OpenType shaping flags | `font-feature-settings: 'liga' 1, 'calt' 1, 'kern' 1` |
| 6 | Arial renders matras floating | SolaimanLipi renders conjuncts correctly |
| 7 | 44px buttons (iOS default) | 52px minimum (BD thumb zone standard) |
| 8 | Purple-blue gradients | Teal `#0F4C5C` + Saffron `#FF9933` + Ivory `#FAF7F2` |
| 9 | No Bijoy-ANSI fallback | Enterprise BD legacy compatibility |
| 10 | English-only SEO meta | Bangla meta with `og:locale="bn_BD"`, structured data |

</details>

<details>
<summary><h3>🎨 Design System Reference</h3></summary>

### Palette

| Token | Value | Usage |
|-------|-------|-------|
| `--deep-teal` | `#0F4C5C` | Navbar, hero bg, section anchors |
| `--saffron-gold` | `#FF9933` | CTAs, underlines, highlight glows |
| `--justice-red` | `#C8102E` | Micro-accent only (≤ 3% surface area) |
| `--ivory-white` | `#FAF7F2` | Body background (warm, not cold white) |
| `--dhaka-charcoal` | `#1A1A2E` | Dark mode background |

### Typography Stack

| Role | Font | Why |
|------|------|-----|
| Display / Hero | SolaimanLipi 900 | Authentic Bangla authority, matra clarity |
| Body | Kalpurush 400–700 | Generous counters, readable at body scale |
| Data / Stats | Nikosh 700 | Monospace-feel for Bangla numerals |
| Latin Accent | DM Serif Display | Pairs with SolaimanLipi for bilingual headers |

### Bangladesh Device Matrix

| Segment | Device | Screen | Connection | Priority |
|---------|--------|--------|------------|----------|
| Primary | Xiaomi Redmi 10 | 375–390px | GP 4G 18Mbps | Highest |
| Secondary | Samsung A-series | 390–414px | Robi 14Mbps | High |
| Desktop | Any 1280px+ | 1280px+ | Fiber/WiFi | Medium |

</details>

<details>
<summary><h3>📏 Pre-Delivery Checklist (Runs Automatically)</h3></summary>

```
BANGLA SCRIPT:
[ ] SolaimanLipi loaded from lipighor.com (Network tab verified)
[ ] font-feature-settings: 'liga' 1, 'calt' 1 applied
[ ] line-height ≥ 1.7 on body, 1.2 minimum on display
[ ] No Arial / Inter / Roboto on Bengali text
[ ] lang="bn" on all Bengali containers

MOBILE (375px baseline — BD standard):
[ ] CTA buttons ≥ 52px touch targets
[ ] No horizontal scroll at 320px
[ ] Bottom nav clear of device home indicator

PERFORMANCE (GP 4G target — 18Mbps / 45ms):
[ ] LCP < 2s
[ ] SolaimanLipi subset: Bengali Unicode block only (~40KB vs 120KB full)
[ ] Images: WebP + loading="lazy"

DESIGN QUALITY:
[ ] One signature moment (matra cascade / Dhaka texture / duotone)
[ ] Zero purple-blue gradients
[ ] Teal + Saffron + Ivory palette consistent throughout
```

</details>

---

## 📁 Repository Structure

```
bangla-typography-skill/
│
├── README.md                         ← You are here
├── SKILL.md                          ← 🧠 Main AI instruction file
│
└── references/
    ├── bangla-typography-anatomy.md  ← মাত্রা, কার, হসন্ত — script rendering rules
    ├── bd-isp-performance.md         ← GP/Robi/Airtel latency optimization
    ├── bijoy-fallback.md             ← Legacy Bijoy-ANSI enterprise compatibility
    ├── content-ethics.md             ← Victim anonymization + trauma-informed copy
    └── examples.md                   ← Before/after code breakdowns
```

The AI loads `SKILL.md` immediately on activation. Reference files are pulled only when needed — `bd-isp-performance.md` for font optimization, `bijoy-fallback.md` for government/NGO legacy builds, `content-ethics.md` for survivor-story components.

---

## ℹ️ Version History

- **1.0.0** — Initial release. Full design system, 10 typography error fixes, BD device matrix, GP 4G performance budget, Bijoy-ANSI fallback, content ethics patterns, pre-delivery checklist.

---

## 📄 License

MIT — free to use, fork, extend, and deploy for any Bangladeshi project.

---

*Built for the 230 million Bangla speakers who deserve first-class digital experiences.*

**আমরা একসাথে ন্যায় প্রতিষ্ঠা করব।** — We will establish justice together.
