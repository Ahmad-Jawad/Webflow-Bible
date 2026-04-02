# 02 — Core Structure, Spacing & Typography: The Complete Reference

## Table of Contents
1. Core Page Structure — Every Class Explained
2. page-wrapper — Complete Guide
3. main-wrapper — Complete Guide
4. section_[name] — Complete Guide
5. padding-global — Complete Guide
6. padding-section-[size] — Complete Guide
7. container-[size] — Complete Guide
8. Combining padding-global + padding-section (Same Div)
9. Structure Flexibility & Variations
10. Spacing System — Complete Guide
11. Spacing Block Strategy (spacer- classes)
12. Spacing Block Strategy (padding-bottom + padding-size)
13. Spacing Wrapper Strategy
14. When to Use Utility Spacing vs Custom Spacing
15. Spacing at Different Breakpoints
16. Sizes & Rem Units — Complete Guide
17. The 4pt Grid System
18. Why Client-First Keeps 1rem = 16px
19. Complete Size Scale
20. Typography Strategy — Complete Guide
21. Body Tag as Typography Default
22. HTML Tags as Default Typography
23. Typography Utility Classes
24. Heading Style Switch (heading-style-h*)
25. When to Apply Typography Classes
26. Typography and SEO (Heading Tag vs Visual Size)
27. Rich Text Styling Strategy
28. Responsive Typography
29. Custom Typography (When Utility Isn't Enough)
30. Font Loading Strategy

---

## 1. Core Page Structure

Every Client-First page follows this exact nesting:

```
page-wrapper                                  ← wraps literally everything
  [nav/header component]                      ← OUTSIDE main-wrapper
  main-wrapper (<main> HTML tag)              ← wraps all "main" content
    section_hero (<section> HTML tag)          ← descriptive section name
      padding-global + padding-section-large   ← SAME div — horizontal + vertical padding
        container-large                        ← max-width + centering
          [actual section content]             ← your design
    section_about
      padding-global + padding-section-medium
        container-medium
          [content]
    section_features
      padding-global + padding-section-large
        container-large
          [content]
    section_cta
      padding-global + padding-section-small
        container-small
          [content]
  [footer component]                           ← OUTSIDE main-wrapper
```

**Why this exact structure:**
- Accessibility: `<main>` helps screen readers find primary content
- Navigator: `section_` classes create a visual sitemap in the Designer
- Global control: `padding-global` and `container-` provide site-wide controls
- Flexibility: each layer can be independently adjusted
- Consistency: every developer knows where to find what

---

## 2. page-wrapper — Complete Guide

**What it is:** The outermost Div Block that wraps every single element on the page — nav, main content, footer, everything.

**HTML tag:** `<div>` (default, no special tag needed)

**Default styles:** None required. Apply styles only if needed.

**Use cases:**
- **Copy/paste entire page:** Select page-wrapper in Navigator → copy → paste to new page = entire page duplicated
- **Page-level overflow control:** Apply `overflow: hidden` to prevent horizontal scroll from rogue elements. **Caution:** This BREAKS CSS `position: sticky` on all nested elements. Use sparingly.
- **Keep body tag clean:** In Client-First, the `<body>` tag should only have typography and background-color styles. Any page-level custom styles go on `page-wrapper` instead.
- **Page-specific styles:** If one page needs a unique background or page-level style, you can add a combo class like `page-wrapper is-dark`

**What NOT to do:**
- Don't heavily style page-wrapper (it should be structural, not decorative)
- Don't put unique layout styles here (that's what section_ and container classes are for)
- Don't forget it when building new pages

---

## 3. main-wrapper — Complete Guide

**What it is:** The wrapper for the primary content of the page, excluding navigation and footer.

**HTML tag:** `<main>` — set this in the element's Settings panel. This is important for accessibility.

**Default styles:** None required. Can apply if needed.

**What goes INSIDE:** All `section_` wrappers and page content sections.

**What stays OUTSIDE:** 
- Navigation/header component
- Footer component
- Modals/overlays (if they're page-level)

**Why it exists:**
- **Accessibility:** Screen readers use the `<main>` landmark to jump directly to content. The `<main>` tag tells assistive technology: "this is the primary content, skip the nav."
- **SEO:** Search engines use `<main>` to understand page content hierarchy.
- **Standards compliance:** HTML5 specification recommends exactly one `<main>` element per page.

---

## 4. section_[name] — Complete Guide

**What it is:** A Div Block wrapping each section of content. Named descriptively to identify the section.

**HTML tag:** `<section>` — set this in Settings panel.

**Class format:** `section_[descriptive-identifier]`

**Examples:**
```
section_hero
section_about
section_how-it-works
section_features
section_testimonials
section_pricing
section_faq
section_blog-list
section_team
section_contact
section_cta
section_partners
section_stats
section_newsletter
```

**Primary purpose — Navigator UX:**
The section_ class creates a visual sitemap of the page in Webflow's Navigator panel. This is primarily a DESIGNER UX decision — it makes development faster and clearer.

Benefits:
- Click a section in Navigator → page anchor-scrolls to that section
- Developers instantly see the page structure
- Clients understand the page organization
- Easy to reorder, find, and manage sections

**Styling rules:**
- **Avoid applying styles directly to section_[name] if possible.** Keep them structural/identification.
- For global section styling (dark background, etc.), use a combo class: `section_testimonials section-style-dark`
- The global combo `section-style-dark` can set `background-color` and `color` once and be reused on any section.
- If a section needs unique padding or styling, it's OK to apply styles to the section_ class — but prefer the padding-section utility classes first.

**The section_ folder:** All section classes go into the `section_` folder in the Styles panel, keeping them organized and separate from component classes.

---

## 5. padding-global — Complete Guide

**What it is:** A Div Block that provides consistent horizontal (left/right) padding across the entire site.

**Styles — ONLY these CSS properties:**
```
padding-left: [value]
padding-right: [value]
```
Values are typically 2.5rem (40px) on desktop, reducing on tablet/mobile breakpoints.

**Why it's separate:**
Horizontal page padding is decoupled from max-width (container) and vertical spacing (padding-section) so they can be used independently.

**Placement:** Directly inside each `section_[name]`, wrapping the container:
```
section_hero
  padding-global ← here
    container-large
      [content]
```

**Flexibility:** `padding-global` can be placed:
- As a PARENT of `container-[size]` (most common)
- As a CHILD of `container-[size]` (rare)
- Or both together (edge case)

Each produces a different layout. The first (parent of container) is standard.

**Responsive behavior:**
Set breakpoint overrides on the `padding-global` class to reduce horizontal padding on smaller screens:
- Desktop: `padding-left: 2.5rem` / `padding-right: 2.5rem`
- Tablet: `padding-left: 2rem` / `padding-right: 2rem`
- Mobile landscape: `padding-left: 1.5rem` / `padding-right: 1.5rem`
- Mobile portrait: `padding-left: 1.25rem` / `padding-right: 1.25rem`

One change here updates every section on every page.

---

## 6. padding-section-[size] — Complete Guide

**What it is:** A utility class providing consistent vertical (top/bottom) section spacing.

**Sizes in the cloneable:**
```
padding-section-small   → smaller vertical padding
padding-section-medium  → medium vertical padding
padding-section-large   → larger vertical padding
```

**Styles — ONLY these CSS properties:**
```
padding-top: [value]
padding-bottom: [value]
```

**Typical default values:**
```
padding-section-small:  3rem top/bottom (48px)
padding-section-medium: 5rem top/bottom (80px)
padding-section-large:  8rem top/bottom (128px)
```
(These reduce at smaller breakpoints)

**Critical implementation detail:** `padding-section-[size]` goes on the **SAME div** as `padding-global`:
```
section_hero
  padding-global + padding-section-large  ← SAME element, two classes
    container-large
      [content]
```

This reduces nesting (one fewer div) and keeps the structure clean.

**Choosing a size:**
- `padding-section-large` — hero sections, major content sections, spacious feel
- `padding-section-medium` — most standard content sections
- `padding-section-small` — CTAs, banners, compact sections, sections close together

**Unique section spacing:**
If one section needs custom padding different from the three sizes, apply the unique padding values directly on that section's `section_[name]` class.

---

## 7. container-[size] — Complete Guide

**What it is:** A Div Block that centers content and constrains max-width.

**Styles:**
```
margin-left: auto
margin-right: auto
width: 100%
max-width: [value]
```

**Default sizes in cloneable:**
```
container-small:  48rem (768px)
container-medium: 64rem (1024px)
container-large:  80rem (1280px)
```

**Customization:** These values should be adjusted per project based on the design. You can also add more sizes: `container-xlarge`, `container-xsmall`, etc.

**Usage:** Most page content sits inside a container. The container prevents content from stretching edge-to-edge on ultra-wide screens.

**When to NOT use a container:**
- Full-bleed backgrounds (the background goes on `section_` or `padding-global`, content still uses a container)
- Full-width elements that intentionally span the viewport
- Overlay/modal content that covers the screen

---

## 8. Combining padding-global + padding-section

**Key implementation:** These two classes go on the SAME div element.

```html
<!-- In Webflow structure: -->
section_hero
  div.padding-global.padding-section-large   ← one div, two classes
    div.container-large
      [content]
```

**Why on the same div?** Reduces unnecessary nesting. `padding-global` sets left/right padding. `padding-section-large` sets top/bottom padding. There's no CSS conflict because they target different sides.

**This is NOT deep stacking.** Two classes with complementary, non-overlapping styles is perfectly fine. Deep stacking means 4+ classes competing for the same CSS properties.

---

## 9. Structure Flexibility

While the standard structure works for 90% of cases, Client-First allows flexibility:

**Full-bleed section with contained content:**
```
section_hero (background image/color on this element)
  padding-global + padding-section-large
    container-large
      [content centered within max-width]
```

**Full-width content (no container):**
```
section_gallery
  padding-global + padding-section-medium
    [content spans full width minus horizontal padding]
```

**No padding (edge-to-edge):**
```
section_hero-fullbleed
  [content goes to screen edges]
```

**Nested containers:**
```
section_about
  padding-global + padding-section-large
    container-large
      [intro text at full container width]
      container-small
        [narrow column content within the larger container]
```

---

## 10. Spacing System — Complete Guide

Client-First provides multiple spacing strategies. Use the one that fits each situation.

### Three Approaches:
1. **Spacing blocks** — empty divs that create vertical space between siblings
2. **Spacing wrappers** — margin/padding utility classes on wrapper elements
3. **Custom class spacing** — bespoke spacing on custom component classes

### When to Use Each:
- **Spacing blocks:** Quick vertical spacing between elements within a section. Good for consistent, adjustable gaps.
- **Spacing wrappers:** When an element group needs padding around it, or when margin needs to be applied globally.
- **Custom class spacing:** When a component has unique, fixed spacing that shouldn't change with global utility updates.

---

## 11. Spacing Block Strategy — spacer- Classes

**Concept:** An empty Div Block with a `spacer-[size]` class creates vertical space between two sibling elements.

```
[heading element]
div.spacer-medium          ← empty div that creates 1.5rem of space
[paragraph element]
div.spacer-large           ← empty div that creates 2rem of space
[button element]
```

**The spacer- classes in the cloneable:**
```
spacer-xxsmall  → 0.25rem (4px)
spacer-xsmall   → 0.5rem  (8px)
spacer-small    → 1rem    (16px)
spacer-medium   → 1.5rem  (24px)
spacer-large    → 2rem    (32px)
spacer-xlarge   → 3rem    (48px)
spacer-xxlarge  → 4rem    (64px)
spacer-huge     → 5rem    (80px)
spacer-xhuge    → 6rem    (96px)
```

**How they work:** Each spacer class uses `padding-top` (or `padding-bottom`) to create its height. The div has no content — it's a pure spacing element.

**Advantages:**
- Single class per spacing element
- Easy to see spacing in the Navigator (each spacer is visible in the element tree)
- Easy to change — swap `spacer-medium` to `spacer-large` with one click
- Global: changing `spacer-medium`'s value updates every instance

**Responsive:** Set breakpoint overrides on each spacer class to reduce spacing on smaller screens. One change cascades globally.

---

## 12. Spacing Block Strategy — padding-bottom + padding-[size]

**Alternative to spacer- classes.** Uses a combo class approach:

```
[heading element]
div.padding-bottom.padding-medium    ← empty div with two classes
[paragraph element]
```

**How it works:** `padding-bottom` is the base class (sets `padding-bottom` direction). `padding-medium` is the size combo that sets the value.

**Advantage over spacer-:** Uses the same size scale as the general spacing system. Integrates with the margin/padding wrapper strategy.

**Disadvantage vs spacer-:** Two classes instead of one per spacing element.

**Recommendation:** Either system works. `spacer-` is simpler (one class). Choose one and use it consistently.

---

## 13. Spacing Wrapper Strategy

Instead of empty spacing blocks, apply margin/padding utility classes to wrapper divs around content.

**Example:** A content wrapper with bottom margin:
```
div.margin-bottom.margin-large
  [heading]
  [paragraph]
div.margin-bottom.margin-medium
  [another content group]
```

**Direction classes (base):**
```
margin-top, margin-bottom, margin-left, margin-right
padding-top, padding-bottom, padding-left, padding-right
```

**Size combos:**
```
margin-xxsmall / padding-xxsmall  → 0.25rem
margin-xsmall / padding-xsmall   → 0.5rem
margin-small / padding-small     → 1rem
margin-medium / padding-medium   → 1.5rem
margin-large / padding-large     → 2rem
margin-xlarge / padding-xlarge   → 3rem
margin-xxlarge / padding-xxlarge → 4rem
```

**Usage:** `margin-bottom margin-large` = combo class. `margin-bottom` is base, `margin-large` adds the value.

---

## 14. Utility Spacing vs Custom Spacing

**Use utility spacing when:**
- The space should stay consistent with the global scale
- Changing the global spacing scale should update this element
- The spacing is a standard gap between content blocks

**Use custom class spacing when:**
- The component has a fixed design spec (e.g., "always 12px gap")
- The spacing is unique to this component and shouldn't change with global updates
- You're building a tight component where utility classes add unnecessary complexity

---

## 15. Spacing at Different Breakpoints

All spacing utility classes should have breakpoint overrides:
- Desktop: full size
- Tablet: ~75% of desktop
- Mobile landscape: ~60% of desktop
- Mobile portrait: ~50% of desktop

These are set once on the utility classes and cascade globally. This is one of the most powerful aspects of the utility spacing system.

---

## 16-19. Sizes & Rem Units

### Why Rem
- Scales with user's browser font-size preference (accessibility)
- One source of truth (html font-size)
- Consistent relative scaling across the project

### Client-First Keeps 1rem = 16px
**Critical:** Client-First does NOT change the root font-size to 10px (62.5% trick) or any other value. It keeps the browser default of 16px.

**Why:** Changing root font-size breaks user accessibility preferences, affects third-party widgets, and creates confusion when rem values don't match intuitive pixel values.

### The 4pt Grid System
All measurements are multiples of 4px (0.25rem):
```
4px   = 0.25rem
8px   = 0.5rem
12px  = 0.75rem
16px  = 1rem
20px  = 1.25rem
24px  = 1.5rem
28px  = 1.75rem
32px  = 2rem
36px  = 2.25rem
40px  = 2.5rem
48px  = 3rem
56px  = 3.5rem
64px  = 4rem
72px  = 4.5rem
80px  = 5rem
96px  = 6rem
128px = 8rem
```

### Named Size Scale
```
xxsmall  = 0.25rem  (4px)
xsmall   = 0.5rem   (8px)
small    = 1rem     (16px)
medium   = 1.5rem   (24px)
large    = 2rem     (32px)
xlarge   = 3rem     (48px)
xxlarge  = 4rem     (64px)
huge     = 5rem     (80px)
xhuge    = 6rem     (96px)
```

---

## 20-30. Typography

### Body Tag as Default
Set base typography on `<body>`:
- `font-family`: project's primary typeface
- `font-size`: 1rem (16px)
- `font-weight`: 400 (regular)
- `line-height`: 1.5 (or project-specific)
- `color`: primary text color
- `letter-spacing`: 0 (or project-specific)

All text elements inherit from body. This is the "default" — classes only needed for variations.

### HTML Tags as Default Typography
Define styles for `H1` through `H6`, `p`, `a`, `blockquote`, `figcaption`, `label` at the tag level.

**In Webflow:** Style the "All H1 Headings" tag, "All H2 Headings" tag, etc. in the Styles panel. These become the project defaults.

**Goal:** Most headings should work WITHOUT any class. The tag-level styles should handle the majority of cases.

### Typography Utility Classes
Apply only when there's a variation from the default:

**text-size- classes:**
```
text-size-tiny    → smallest text (captions, fine print)
text-size-small   → smaller than body (helper text, metadata)
text-size-medium  → body size (matches default, used for explicit declaration)
text-size-regular → alternative name for body-size text
text-size-large   → larger than body
text-size-xlarge  → heading-sized body text
text-size-xxlarge → display text
```

**heading-style- classes (heading style switch):**
```
heading-style-h1 → makes any element look like an H1
heading-style-h2 → makes any element look like an H2
heading-style-h3 → makes any element look like an H3
heading-style-h4 → makes any element look like an H4
heading-style-h5 → makes any element look like an H5
heading-style-h6 → makes any element look like an H6
```

**Use case:** SEO requires H1 tag, but design wants it to look like H2 → apply `heading-style-h2` to the H1 element. Semantic HTML preserved, visual style matched.

**text-weight- classes:**
```
text-weight-light     → 300
text-weight-normal    → 400
text-weight-medium    → 500
text-weight-semibold  → 600
text-weight-bold      → 700
text-weight-xbold     → 800
```

**text-style- classes:**
```
text-style-italic
text-style-strikethrough
text-style-nowrap
text-style-uppercase
text-style-link
text-style-allcaps
```

**text-color- classes:**
```
text-color-primary    → default text color
text-color-secondary  → lighter/muted text
text-color-tertiary   → even more muted
text-color-white      → white text (on dark backgrounds)
text-color-brand      → brand accent color
```

**text-align- classes:**
```
text-align-left
text-align-center
text-align-right
```

### Rich Text Styling
Style Rich Text content globally via the Rich Text element's nested selectors:
- "All H2" inside Rich Text → styles all H2s in rich text blocks
- "All Paragraphs" → paragraph spacing
- "All Links" → link color and hover
- "All Images" → image spacing and sizing
- "All Lists" → list styling
- "All Blockquotes" → quote styling

**This is set ONCE and applies to all Rich Text blocks project-wide.** Changes cascade to every blog post, case study, etc.

### Responsive Typography
Set breakpoint overrides on each typography utility class. Since every text element using `text-size-large` shares the same class, one breakpoint change updates all of them.

**Typical responsive behavior:**
- Desktop: full size
- Tablet: ~90% of desktop
- Mobile landscape: ~80% of desktop
- Mobile portrait: ~70-75% of desktop

### Font Loading
- Use Webflow's built-in Google Fonts or upload custom fonts via Project Settings → Fonts
- For custom fonts: upload WOFF2 format (best compression + support)
- Set `font-display: swap` for web fonts to avoid FOIT (flash of invisible text)
- Load only the weights and styles actually used in the project

---

**Sources:** https://finsweet.com/client-first/docs/core-structure-strategy, https://finsweet.com/client-first/docs/spacing-strategy, https://finsweet.com/client-first/docs/sizes-and-rem, https://finsweet.com/client-first/docs/typography-strategy
