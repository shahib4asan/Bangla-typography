# Bangladesh ISP Performance Guide
## Optimizing for Grameenphone / Robi / Airtel BD Latency

### BD Network Reality (2026)

| ISP | Avg 4G Speed | Latency | Coverage |
|-----|-------------|---------|----------|
| Grameenphone | 18 Mbps | 45ms | 97% |
| Robi | 14 Mbps | 55ms | 90% |
| Airtel BD | 12 Mbps | 60ms | 85% |
| Teletalk | 8 Mbps | 80ms | 75% |

**Target**: LCP < 2s on Grameenphone 4G (18 Mbps, 45ms)

### Font Loading Strategy

```html
<!-- Priority: preconnect before everything -->
<link rel="preconnect" href="https://lipighor.com" crossorigin />
<link rel="dns-prefetch" href="https://lipighor.com" />

<!-- Inline critical font-face declaration to avoid FOIT -->
<style>
  /* Inline this in <head> — DO NOT link external CSS for fonts */
  @font-face {
    font-family: 'SolaimanLipi';
    src: url('/fonts/SolaimanLipi-subset.woff2') format('woff2');
    font-display: swap;  /* Show system font immediately, swap when loaded */
    font-weight: 700 900;
    unicode-range: U+0980-09FF; /* Bengali only — ~40KB vs 120KB full */
  }
</style>
```

### Image Optimization

```astro
---
// Use Astro's built-in image optimization
import { Image } from 'astro:assets';
---
<Image 
  src={heroImage}
  alt="ক্যাম্পাস অ্যাম্বাসেডর"
  width={800}
  height={600}
  format="webp"
  quality={80}
  loading="eager"  <!-- Hero images: eager -->
/>

<!-- Below fold: lazy -->
<Image src={cardImage} loading="lazy" format="avif" quality={75} />
```

### Astro Performance Config

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import tailwind from '@astrojs/tailwind';

export default defineConfig({
  integrations: [tailwind()],
  build: {
    inlineStylesheets: 'auto',  // Inline small CSS (<4KB)
  },
  vite: {
    build: {
      rollupOptions: {
        output: {
          manualChunks: {
            'gsap': ['gsap'],  // Split GSAP to separate chunk
          }
        }
      }
    }
  }
});
```

### CDN Setup for BD ISPs

Recommended CDN edge nodes with BD PoP:
- **Cloudflare**: Bangladesh PoP in Dhaka (DTTT-1)
- **Fastly**: Routes through Singapore (acceptable latency)
- **Bunny CDN**: Dhaka edge available — best for lipighor.com font mirror

### Core Web Vitals Targets for BD

```
LCP  < 2.0s  (BD 4G benchmark)
FID  < 100ms
CLS  < 0.1
INP  < 200ms
TTFB < 800ms
```

### Font Subsetting Command

```bash
# Subset SolaimanLipi to Bengali Unicode only (reduces ~75% file size)
pyftsubset SolaimanLipi.ttf \
  --unicodes="U+0020-007E,U+0980-09FF,U+200C,U+200D" \
  --layout-features="liga,calt,kern" \
  --output-file=SolaimanLipi-subset.woff2 \
  --flavor=woff2
```
