# 07 — Custom Code: JS, CSS, IX2, GSAP & Finsweet Attributes

## Table of Contents
1. Where Code Lives in Webflow — Precedence & Scope
2. JavaScript Patterns for Webflow
3. Targeting Elements (data-attributes vs classes)
4. Event Handling & Dynamic Content
5. jQuery in Webflow
6. CSS Embed Patterns
7. CSS Custom Properties via Embeds
8. The Global Styles Embed
9. Webflow Interactions (IX2) — Complete Guide
10. Every IX2 Trigger
11. Every IX2 Action
12. IX2 Targeting Options
13. IX2 Limitations
14. Client-First Interaction Naming
15. GSAP in Webflow — Complete Guide
16. GSAP + ScrollTrigger Recipes
17. GSAP + SplitType Text Animations
18. GSAP Horizontal Scroll
19. GSAP Stagger Animations
20. GSAP + Lottie
21. Finsweet Attributes — Complete Non-CMS Reference
22. Third-Party Script Loading Strategy
23. Common Third-Party Integrations
24. Custom Attributes Strategy
25. Performance & Core Web Vitals
26. Debugging — Every Common Gotcha

---

## 1. Where Code Lives

| Location | Scope | Loads | When to Use |
|---|---|---|---|
| Project Settings → Head | All pages | Before DOM renders (blocking) | Critical CSS, fonts, early analytics, meta tags |
| Project Settings → Footer | All pages | Before `</body>` (non-blocking) | Global JS, libraries, Finsweet Attributes |
| Page Settings → Head | Single page | Before that page's DOM | Page-specific meta, page-specific critical CSS |
| Page Settings → Footer | Single page | Before `</body>` on that page | Page-specific JS |
| Embed element (body) | Where placed in DOM | With surrounding content | Component-specific code, inline styles/scripts |
| Rich Text embed | Inside CMS content | With Rich Text content | CMS-authored embeds (use carefully) |

**Precedence:** Head loads first (blocks rendering) → Body content loads → Footer code runs last. For JS, footer is preferred (doesn't block page paint). For CSS, Head is preferred (styles ready before content renders).

**Critical:** Custom code does NOT render in the Designer preview. You must publish (staging or production) to test.

---

## 2-4. JavaScript Patterns

### DOMContentLoaded Wrapper
```javascript
document.addEventListener('DOMContentLoaded', function() {
  // All your code here — DOM is ready
});
```

### Targeting Elements
**ALWAYS prefer data attributes over class selectors:**
```html
<!-- In Webflow: Settings panel → Custom Attributes -->
<!-- Name: data-element  Value: hero-cta -->
```
```javascript
const heroCta = document.querySelector('[data-element="hero-cta"]');
const allCards = document.querySelectorAll('[data-element="card"]');
```

**Why not classes?** Client-First class names describe styling. They can change during redesigns. Data attributes are intentional hooks that survive design changes.

### Common JS Patterns

**Toggle class on click:**
```javascript
document.addEventListener('DOMContentLoaded', function() {
  const trigger = document.querySelector('[data-toggle="menu"]');
  const target = document.querySelector('[data-target="mobile-menu"]');
  if (trigger && target) {
    trigger.addEventListener('click', function() {
      target.classList.toggle('is-open');
      this.classList.toggle('is-active');
    });
  }
});
```

**Scroll-based navigation style:**
```javascript
document.addEventListener('DOMContentLoaded', function() {
  const nav = document.querySelector('[data-element="navbar"]');
  let lastScroll = 0;
  window.addEventListener('scroll', function() {
    const currentScroll = window.scrollY;
    if (currentScroll > 100) {
      nav.classList.add('is-scrolled');
    } else {
      nav.classList.remove('is-scrolled');
    }
    if (currentScroll > lastScroll && currentScroll > 200) {
      nav.classList.add('is-hidden'); // hide on scroll down
    } else {
      nav.classList.remove('is-hidden'); // show on scroll up
    }
    lastScroll = currentScroll;
  });
});
```

**Event delegation (for dynamically loaded CMS content):**
```javascript
// Use delegation on a parent that always exists
document.addEventListener('DOMContentLoaded', function() {
  document.querySelector('[data-element="card-grid"]').addEventListener('click', function(e) {
    const card = e.target.closest('[data-element="card"]');
    if (card) {
      // Handle card click — works even for CMS load-more items
    }
  });
});
```

**Read CMS value in JS (via data attribute):**
```html
<!-- In Webflow: bind data-price attribute to CMS Number field -->
<div data-element="product" data-price="29.99">...</div>
```
```javascript
const price = parseFloat(element.getAttribute('data-price'));
```

**Copy to clipboard:**
```javascript
document.querySelectorAll('[data-action="copy"]').forEach(function(btn) {
  btn.addEventListener('click', function() {
    const text = this.getAttribute('data-copy-text');
    navigator.clipboard.writeText(text).then(function() {
      btn.textContent = 'Copied!';
      setTimeout(() => btn.textContent = 'Copy', 2000);
    });
  });
});
```

**Current year (footer copyright):**
```javascript
document.querySelectorAll('[data-element="year"]').forEach(function(el) {
  el.textContent = new Date().getFullYear();
});
```

---

## 5. jQuery in Webflow

Webflow includes jQuery (~85KB) by default. Can be disabled in Project Settings.

**If using jQuery:**
```javascript
$(document).ready(function() {
  // jQuery code
  $('.trigger').on('click', function() {
    $(this).siblings('.content').slideToggle(300);
  });
});
```

**jQuery dependency warning:** Webflow's native Interactions (IX2) REQUIRE jQuery. If you disable jQuery, IX2 animations will break.

**Recommendation:** If your only jQuery use is IX2, keep it enabled. If you're writing all custom JS and not using IX2, you can disable jQuery and save ~85KB.

---

## 6-8. CSS Embed Patterns

### Global CSS (Project Head)
```html
<style>
/* Smooth scrolling */
html { scroll-behavior: smooth; }

/* Custom scrollbar */
::-webkit-scrollbar { width: 8px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--color--neutral-400); border-radius: 4px; }

/* Selection color */
::selection { background: var(--color--brand-primary); color: white; }

/* Rich Text scroll margin for fixed nav */
.text-rich-color h2, .text-rich-color h3 { scroll-margin-top: 100px; }

/* Reduced motion preference */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
```

### Component CSS (Embed element near component)
```html
<style>
.pricing-table_card { transition: transform 0.3s ease, box-shadow 0.3s ease; }
.pricing-table_card:hover { transform: translateY(-4px); box-shadow: 0 12px 32px rgba(0,0,0,0.1); }
</style>
```

### CSS Custom Properties
```html
<style>
:root {
  --transition-fast: 0.15s ease;
  --transition-base: 0.3s ease;
  --transition-slow: 0.5s ease;
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.08);
  --shadow-md: 0 4px 12px rgba(0,0,0,0.1);
  --shadow-lg: 0 12px 32px rgba(0,0,0,0.12);
  --shadow-xl: 0 20px 48px rgba(0,0,0,0.15);
  --radius-sm: 0.25rem;
  --radius-md: 0.5rem;
  --radius-lg: 1rem;
  --radius-xl: 1.5rem;
  --radius-full: 9999px;
}
</style>
```

---

## 9-14. Webflow Interactions (IX2)

### Every IX2 Trigger

**Element Triggers:**
| Trigger | When It Fires | Common Use |
|---|---|---|
| Mouse click (tap) | Element clicked/tapped | Accordion, modal, toggle |
| Mouse hover | Mouse enters/leaves element | Card hover effects, tooltip |
| Mouse move over element | Mouse moves within element bounds | Parallax cursor effects |
| Scroll into view | Element enters viewport | Reveal animations |
| While scrolling in view | Element is being scrolled through | Parallax, progress bars |

**Page Triggers:**
| Trigger | When It Fires | Common Use |
|---|---|---|
| While page is scrolling | Any scroll position on page | Nav show/hide, progress indicator |
| Page load | Page finishes loading | Intro animations, loader |
| Page scrolled | Legacy — use While Page is Scrolling | |
| Mouse move in viewport | Mouse moves anywhere on page | Background parallax, cursor follower |

### Every IX2 Action

| Action | What It Does |
|---|---|
| Move | Translate X, Y, Z |
| Scale | Scale X, Y |
| Rotate | Rotate X, Y, Z |
| Width | Animate width |
| Height | Animate height |
| Opacity | Animate opacity (0-100%) |
| Background Color | Animate background color |
| Border Color | Animate border color |
| Color | Animate text color |
| Blur | Animate CSS filter blur |
| Set | Immediately set a property (no animation) |

Each action supports: duration, delay, easing curve.

### IX2 Targeting
- **Trigger element:** Animate the element that was triggered
- **Class:** Animate ALL elements with a specific class on the page
- **Children:** Animate direct children of the trigger
- **Siblings:** Animate siblings of the trigger
- **Parent:** Animate parent of the trigger
- **Interaction trigger:** Specific target selection in the panel

### IX2 Limitations (important)
- No conditional logic (if/else) — every trigger always fires
- Cannot run arbitrary JavaScript
- Cannot read/write element content or attributes
- Cannot be triggered programmatically from custom JS
- Complex chained animations become unwieldy
- Animation data stored in project file — adds page weight
- No timeline scrubbing or advanced easing (use GSAP for these)

---

## 15-20. GSAP in Webflow

### Loading GSAP
```html
<!-- Project Settings → Footer (before </body>) -->
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/ScrollTrigger.min.js"></script>
<!-- Optional plugins: -->
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/ScrollToPlugin.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/Flip.min.js"></script>
```

### ScrollTrigger — Fade Up on Scroll
```javascript
document.addEventListener('DOMContentLoaded', function() {
  gsap.registerPlugin(ScrollTrigger);
  gsap.utils.toArray('[data-animate="fade-up"]').forEach(function(el) {
    gsap.from(el, {
      y: 40, opacity: 0, duration: 0.8, ease: 'power2.out',
      scrollTrigger: { trigger: el, start: 'top 85%', toggleActions: 'play none none none' }
    });
  });
});
```

### Staggered Grid Reveal
```javascript
gsap.from('[data-animate="stagger"]', {
  y: 30, opacity: 0, duration: 0.6, stagger: 0.1, ease: 'power2.out',
  scrollTrigger: { trigger: '[data-wrapper="grid"]', start: 'top 80%' }
});
```

### Horizontal Scroll Section
```javascript
const panels = gsap.utils.toArray('[data-scroll="panel"]');
gsap.to(panels, {
  xPercent: -100 * (panels.length - 1), ease: 'none',
  scrollTrigger: {
    trigger: '[data-scroll="container"]', pin: true, scrub: 1,
    snap: 1 / (panels.length - 1),
    end: () => '+=' + document.querySelector('[data-scroll="container"]').offsetWidth
  }
});
```

### Text Split + Animate
```html
<script src="https://cdn.jsdelivr.net/npm/split-type@0.3.3/umd/index.min.js"></script>
<script>
document.addEventListener('DOMContentLoaded', function() {
  gsap.registerPlugin(ScrollTrigger);
  const targets = document.querySelectorAll('[data-animate="text-reveal"]');
  targets.forEach(function(el) {
    const split = new SplitType(el, { types: 'chars,words' });
    gsap.from(split.chars, {
      y: 20, opacity: 0, duration: 0.4, stagger: 0.02, ease: 'power2.out',
      scrollTrigger: { trigger: el, start: 'top 85%' }
    });
  });
});
</script>
```

### Parallax Background
```javascript
gsap.utils.toArray('[data-animate="parallax"]').forEach(function(el) {
  const speed = el.getAttribute('data-speed') || '0.5';
  gsap.to(el, {
    yPercent: -20 * parseFloat(speed), ease: 'none',
    scrollTrigger: { trigger: el.parentElement, start: 'top bottom', end: 'bottom top', scrub: true }
  });
});
```

### Pinned Section with Scrub
```javascript
gsap.to('[data-animate="progress-bar"]', {
  width: '100%', ease: 'none',
  scrollTrigger: { trigger: '[data-section="features"]', start: 'top top', end: 'bottom bottom', scrub: true, pin: '[data-pin="sidebar"]' }
});
```

---

## 21. Finsweet Non-CMS Attributes

| Attribute | Script | Purpose | Key Params |
|---|---|---|---|
| Accordion | `attributes-accordion` | Accessible accordion | `fs-accordion-element="trigger"/"content"`, `fs-accordion-open="true"` |
| Tabs | `attributes-tabs` | Enhanced tabs | `fs-tabs-element="tabs"/"content"` |
| Modal | `attributes-modal` | Accessible modal | `fs-modal-element="open"/"close"/"overlay"` |
| Mirror | `attributes-mirror` | Mirror click to another element | `fs-mirror-element="trigger"/"target"` |
| Copy Clip | `attributes-copyclip` | Copy text to clipboard | `fs-copyclip-element="trigger"/"value"/"success"` |
| Scroll Disable | `attributes-scrolldisable` | Prevent body scroll | `fs-scrolldisable-element="trigger"` |
| Input Counter | `attributes-inputcounter` | Character count | `fs-inputcounter-element="input"/"count"` |
| Form Submit | `attributes-formsubmit` | Custom form handling | `fs-formsubmit-element="form"` |
| Touch Slider | `attributes-touchslider` | Touch-enabled slider | `fs-touchslider-element="list"/"trigger"` |

---

## 22-25. Third-Party Scripts & Performance

### Loading Strategy
1. **`defer`** (preferred for most scripts): Downloads in parallel, executes after HTML parse, maintains order
2. **`async`**: Downloads in parallel, executes immediately when ready, order NOT guaranteed
3. **Synchronous** (no attribute): Blocks HTML parsing. Avoid unless critical.

### Common Integrations
- **GA4:** Head, async
- **GTM:** Head + Body snippet per GTM instructions
- **Hotjar/Clarity:** Head, async
- **Intercom/Crisp/Drift:** Footer, defer
- **Cookiebot/Osano:** Head per provider
- **Sentry:** Head, async
- **Segment:** Head, async

### Core Web Vitals
- **LCP (Largest Contentful Paint):** Optimize hero images (WebP, proper sizing, preload). Minimize render-blocking scripts in Head.
- **FID/INP (Interaction to Next Paint):** Defer non-critical JS. Avoid long-running scripts.
- **CLS (Cumulative Layout Shift):** Set explicit width/height on images. Avoid dynamic content injection above the fold.

---

## 26. Debugging — Every Common Gotcha

| Problem | Cause | Fix |
|---|---|---|
| Custom code doesn't work | Not published | Publish and test on staging/live |
| Script runs before DOM | Code in Head without DOMContentLoaded | Wrap in DOMContentLoaded or move to Footer |
| IX2 broke after custom code | jQuery disabled or GSAP conflicts | Keep jQuery if using IX2; separate GSAP targets |
| Finsweet not working | Script not loaded or attribute typo | Check Network tab; verify attribute spelling exactly |
| CMS content not updating | Not republished | Republish after CMS edits |
| Styles differ on live site | CSS specificity conflict or cache | Hard refresh (Ctrl+Shift+R); check specificity |
| Works on desktop, not mobile | Missing touch events | Use click (not hover) for mobile; test real devices |
| Elements don't animate | Wrong data attribute or GSAP not loaded | Check console for errors; verify script src URL |
| Interactions replay on tab switch | IX2 re-triggers on visibility change | Use initial state actions or GSAP instead |
| Form not submitting | JS error blocking submission | Check console; ensure no `e.preventDefault()` without `form.submit()` |
