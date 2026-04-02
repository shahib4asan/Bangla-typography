# Content Ethics Guide
## Victim Story Anonymization for Justice Platforms

### Core Principles

1. **Consent First**: No story published without explicit written consent
2. **Anonymization by Default**: Use coded IDs, never real names
3. **No Identifying Details**: Remove university dept specifics, time, location
4. **Trauma-Informed Copy**: Professional, empathetic, non-sensational Bangla

### Anonymization Schema

```js
// Victim identifier format
const victimId = `ভিকটিম-${String(n).padStart(2, '০')}`;
// Output: ভিকটিম-০১, ভিকটিম-০২...

// Allowed fields in public display
const allowedPublicFields = {
  id: 'coded',           // ভিকটিম-০১
  university: 'general', // ঢাকা বিশ্ববিদ্যালয় (not dept/year)
  category: 'type',      // যৌন হয়রানি, অনলাইন স্ক্যাম, ধর্ষণ
  outcome: 'result',     // মামলায় জয়, ক্ষতিপূরণ পুনরুদ্ধার
  quote: 'approved',     // Consent-verified, edited quote only
};

// NEVER display in public
const forbiddenFields = [
  'realName', 'age', 'department', 'year', 
  'exactDate', 'location', 'perpetratorDetails',
  'caseNumber', 'phoneNumber', 'email'
];
```

### Trauma-Informed Bangla Copy Guidelines

```
AVOID (sensational):             USE INSTEAD (empathetic):
────────────────────────────────────────────────────────
"ধর্ষণের শিকার হয়েছিলেন"  →  "সহিংসতার মুখোমুখি হয়েছিলেন"
"নির্যাতিত মহিলা"           →  "সাহসী ব্যক্তি"
"ভয়ানক ঘটনা"               →  "কঠিন পরিস্থিতি"
Case-first framing           →  Survivor-first framing
```

### Approved Category Labels (Bangla)

```
যৌন হয়রানি        — Sexual harassment
সাইবার অপরাধ      — Cyber crime / online scam  
শারীরিক নির্যাতন  — Physical abuse
অর্থনৈতিক প্রতারণা — Financial fraud
গোপনীয়তা লঙ্ঘন   — Privacy violation
```

### Data Handling in Astro (Static Site)

```astro
---
// CORRECT: Stories as static JSON, no PII
// src/data/stories.json — git-committed, pre-anonymized
import stories from '../data/stories.json';

// WRONG: Never fetch victim data client-side from API
// const stories = await fetch('/api/victims'); // NEVER
---
```

### Reporting Form Ethics

```astro
---
// Reporting form must include:
// 1. Explicit opt-in for story publication
// 2. Clear data retention policy (BD Digital Security Act compliant)
// 3. Right to withdraw at any time
---
<form class="report-form" action="/api/report" method="POST">
  <!-- All form data encrypted in transit + at rest -->
  <fieldset>
    <legend class="bn-h3">তথ্য সুরক্ষা সম্মতি</legend>
    <label>
      <input type="checkbox" name="consent_publish" required />
      <span class="bn-body">আমি আমার গল্প বেনামীভাবে প্রকাশ করতে সম্মত</span>
    </label>
    <label>
      <input type="checkbox" name="consent_contact" />
      <span class="bn-body">আমি যোগাযোগের অনুমতি দিচ্ছি</span>
    </label>
  </fieldset>
</form>
```
