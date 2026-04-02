# Bijoy-ANSI Fallback
## Legacy Bangla Compatibility for Enterprise BD Deployments

### When to Use

Bijoy-ANSI encoded text is still prevalent on:
- Government intranet systems (NID, BRTA, NBR)
- Older Prothom Alo / Daily Star archives
- NGO document management systems running Windows 7

### Detection & Conversion Strategy

```js
// Detect Bijoy-encoded text (heuristic: ASCII 128+ in unusual positions)
function isBijoyEncoded(text) {
  const bijoyPattern = /[\x80-\xFF]/;
  return bijoyPattern.test(text) && !/[\u0980-\u09FF]/.test(text);
}

// Use bijoy2unicode npm package for conversion
import { bijoyToUnicode } from 'bijoy2unicode';

function safeBanglaRender(rawText) {
  if (isBijoyEncoded(rawText)) {
    return bijoyToUnicode(rawText);
  }
  return rawText; // Already Unicode
}
```

### CSS Fallback Stack

```css
/* Bijoy-safe font stack for enterprise deployments */
.bijoy-safe {
  font-family: 
    'SolaimanLipi',   /* Primary: lipighor.com */
    'Kalpurush',
    'Nikosh',
    'SutonnyMJ',      /* Bijoy legacy */
    'Vrinda',         /* Windows built-in Bangla */
    sans-serif;
}
```

### Astro Integration

```astro
---
// Detect and convert at build time in Astro
import { bijoyToUnicode } from 'bijoy2unicode';

const rawContent = await fetchContent(); // May be Bijoy-encoded
const safeContent = isBijoyEncoded(rawContent) 
  ? bijoyToUnicode(rawContent) 
  : rawContent;
---
<p class="bn-body">{safeContent}</p>
```
