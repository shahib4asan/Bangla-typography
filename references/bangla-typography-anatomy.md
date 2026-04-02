# Bangla Typography Anatomy
## মাত্রা, কার, হসন্ত — Rendering Rules for Web

### Core Bangla Script Concepts

| Term | Bengali | Web Rule |
|------|---------|----------|
| Matra (মাত্রা) | The horizontal headline bar | Never clip at top; ensure line-height ≥ 1.2 |
| Kar (কার) | Vowel diacritics (া, ি, ী, ু, ূ, ে, ো) | Letter-spacing: 0.02em prevents collision |
| Hasanta (হসন্ত) | Virama ্ — consonant stacking | font-feature-settings: 'liga' 1, 'calt' 1 |
| Akhor (অক্ষর) | Character unit | Generous counter spacing for clarity |
| Juktakkhor (যুক্তাক্ষর) | Conjunct consonants (ক্ষ, জ্ঞ) | Requires OpenType shaping — always use woff2 |

### Font-Feature Settings (Always Include)

```css
.bangla-text {
  font-feature-settings: 
    'liga' 1,    /* Standard ligatures — conjuncts */
    'calt' 1,    /* Contextual alternates */
    'kern' 1;    /* Kerning */
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
}
```

### Critical: Never Break Bengali Words

```css
/* Correct: let Bengali wrap naturally */
.bn-body {
  word-break: normal;
  overflow-wrap: break-word;
  hyphens: none; /* Bengali has no standard hyphenation */
}

/* WRONG — causes broken juktakkhor rendering */
.bn-body {
  word-break: break-all; /* NEVER */
  hyphens: auto;          /* NEVER */
}
```

### SolaimanLipi Specific Rules

```css
/* SolaimanLipi renders thicker than Latin fonts at same size */
/* Compensate: reduce by ~10% where Latin fallback might occur */
.bn-display {
  font-family: 'SolaimanLipi', 'Kalpurush', sans-serif;
  font-weight: 900;
  /* DO NOT use font-weight: bold — use numeric 700/900 */
}

/* Headline spacing: tighten matra overlap */
.bn-hero-text {
  letter-spacing: 0.01em;
  line-height: 1.20;   /* Minimum for matra clearance */
  padding-top: 0.1em;  /* Compensate for matra height */
}
```

### Viewport-Clamp Scale for Bangla

```css
:root {
  /* Bangla needs slightly larger sizes than Latin for same visual weight */
  --bn-text-xs:   clamp(0.9rem,  1.5vw, 1rem);
  --bn-text-sm:   clamp(1rem,    1.8vw, 1.125rem);
  --bn-text-base: clamp(1.0625rem, 2vw, 1.25rem);
  --bn-text-lg:   clamp(1.25rem, 2.5vw, 1.5rem);
  --bn-text-xl:   clamp(1.5rem,  3vw,  2rem);
  --bn-text-2xl:  clamp(2rem,    5vw,  3rem);
  --bn-text-hero: clamp(2.5rem,  7vw,  5rem);
}
```

### Mixed Bangla-English Text

```css
/* When mixing scripts, use this hybrid stack */
.mixed-script {
  font-family: 'SolaimanLipi', 'DM Serif Display', sans-serif;
  /* SolaimanLipi covers Bengali Unicode range */
  /* DM Serif Display covers Latin — both share authority */
}

/* Force Bangla digits (০১২৩ vs 0123) */
.bn-numerals {
  font-variant-numeric: tabular-nums;
  font-feature-settings: 'tnum' 1;
}
```

### Unicode Ranges to Load

```css
/* Bangla Unicode block: U+0980–U+09FF */
@font-face {
  font-family: 'SolaimanLipi';
  unicode-range: 
    U+0980-09FF,  /* Bengali */
    U+0020-007E,  /* Basic Latin */
    U+00A0-00FF;  /* Latin-1 Supplement */
}
```

### RTL-Adjacent Flow Preferences

Bangla is LTR script, but Bangladeshi users exhibit right-anchored visual scanning habits from Arabic/Urdu media exposure. Apply these patterns:

```css
/* Right-align numbers and stats blocks */
.stats-block { text-align: right; }

/* RTL-adjacent: content gravity pulls right on mobile */
@media (max-width: 639px) {
  .testimonial-card__quote { border-left: none; border-right: 3px solid var(--saffron-gold); padding-right: 1em; }
}
```

### Rendering Test String

Always test with this string before shipping:
```
অন্তর্গ্রহ আলো ধাকা — ক্যাম্পাস অ্যাম্বাসেডর ২০২৬
ন্যায় সহায়তা: ধর্ষণ | যৌন হয়রানি | অনলাইন স্ক্যাম
```
Verify: মাত্রা not clipped, যুক্তাক্ষর complete (ন্ত, র্গ্র, ম্প, ম্ব), numerals aligned.
