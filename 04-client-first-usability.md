# 04 — Usability: Fluid Responsive, Semantic HTML & Accessibility

## Table of Contents
1. Fluid Responsive — Complete Guide
2. Implementing Fluid Scaling in Client-First
3. CSS clamp() Explained
4. Fluid Typography Examples
5. Fluid Spacing Examples
6. Tools for Generating Fluid Values
7. Semantic HTML Tags in Webflow — Complete List
8. Setting HTML Tags in Webflow
9. When to Use Each Tag
10. Document Outline & Heading Hierarchy
11. Accessibility — Complete Guide
12. WCAG Compliance Levels
13. Color Contrast Requirements
14. Focus States & Keyboard Navigation
15. Screen Reader Considerations
16. ARIA Attributes in Webflow
17. Skip-to-Content Link
18. Form Accessibility
19. Image Alt Text Strategy
20. Accessible Interactions & Animations
21. Accessibility Testing Tools
22. Client-First Productivity Tips
23. Webflow Productivity Tips

---

## 1-6. Fluid Responsive

### What Is Fluid Responsive?
Instead of fixed breakpoint jumps (e.g., font-size: 48px on desktop → 32px on tablet), fluid responsive makes values scale smoothly between a minimum and maximum based on viewport width.

**Traditional (breakpoint jumps):**
```
Desktop: font-size: 48px
Tablet:  font-size: 36px
Mobile:  font-size: 28px
```
Text jumps abruptly at each breakpoint.

**Fluid (smooth scaling):**
```
font-size: clamp(1.75rem, 1rem + 2.5vw, 3rem);
```
Text scales smoothly between 28px and 48px as viewport changes.

### CSS clamp() Syntax
```css
clamp(minimum, preferred, maximum)
```
- **minimum:** the smallest the value can be (floor)
- **preferred:** the ideal value, usually viewport-relative (e.g., `2.5vw`)
- **maximum:** the largest the value can be (ceiling)

### Implementation in Client-First

**Method 1: Global Styles Embed**
Add fluid CSS to the project's custom code (Head):
```css
<style>
  /* Fluid headings */
  h1 { font-size: clamp(2.25rem, 1.5rem + 3vw, 4rem); }
  h2 { font-size: clamp(1.75rem, 1.25rem + 2vw, 3rem); }
  h3 { font-size: clamp(1.5rem, 1rem + 1.5vw, 2.25rem); }
  h4 { font-size: clamp(1.25rem, 1rem + 1vw, 1.75rem); }
  
  /* Fluid section padding */
  .padding-section-large {
    padding-top: clamp(4rem, 2rem + 5vw, 8rem);
    padding-bottom: clamp(4rem, 2rem + 5vw, 8rem);
  }
  .padding-section-medium {
    padding-top: clamp(3rem, 1.5rem + 3.5vw, 5rem);
    padding-bottom: clamp(3rem, 1.5rem + 3.5vw, 5rem);
  }
  .padding-section-small {
    padding-top: clamp(2rem, 1rem + 2vw, 3rem);
    padding-bottom: clamp(2rem, 1rem + 2vw, 3rem);
  }
  
  /* Fluid spacing blocks */
  .spacer-large { padding-top: clamp(1.5rem, 0.75rem + 1.5vw, 2.5rem); }
  .spacer-xlarge { padding-top: clamp(2rem, 1rem + 2vw, 3.5rem); }
</style>
```

**Method 2: Finsweet's Fluid Responsive Tool**
Finsweet provides a visual tool to generate fluid CSS values. It outputs a single CSS embed you paste into your project.

URL: https://finsweet.com/client-first/docs/fluid-responsive

**Key considerations:**
- Fluid values override Webflow's breakpoint-based values (CSS embed specificity)
- Test at multiple viewport widths, not just breakpoint boundaries
- Ensure minimum sizes are readable on the smallest screens
- Maximum sizes shouldn't be overwhelming on ultra-wide monitors
- clamp() is supported in all modern browsers (no IE11)

### Fluid Typography Scale Example
```css
/* Complete fluid type scale */
.text-size-tiny    { font-size: clamp(0.6875rem, 0.625rem + 0.2vw, 0.75rem); }
.text-size-small   { font-size: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem); }
.text-size-medium  { font-size: clamp(0.875rem, 0.8rem + 0.35vw, 1rem); }
.text-size-regular { font-size: clamp(1rem, 0.9rem + 0.4vw, 1.125rem); }
.text-size-large   { font-size: clamp(1.125rem, 1rem + 0.5vw, 1.375rem); }
.text-size-xlarge  { font-size: clamp(1.25rem, 1rem + 1vw, 1.75rem); }
.text-size-xxlarge { font-size: clamp(1.5rem, 1rem + 2vw, 2.5rem); }
```

### Tools for Generating Fluid Values
- **Utopia** (utopia.fyi) — type and space scale generator with clamp()
- **Fluid Type Scale** (fluid-type-scale.com) — calculates type scales
- **Modern Fluid Typography Editor** — visual clamp() builder
- **Finsweet's built-in tool** in the Client-First docs

---

## 7-10. Semantic HTML Tags

### Complete Tag Reference for Webflow

Every HTML tag you can (and should) set in Webflow, with exact use cases:

| Tag | What It Is | When to Use in Webflow | How to Set |
|---|---|---|---|
| `<header>` | Page header | Nav/header component wrapper | Settings panel → Tag |
| `<nav>` | Navigation | Navigation menu wrapper | Settings panel → Tag |
| `<main>` | Main content | main-wrapper element | Settings panel → Tag |
| `<section>` | Thematic section | Every section_ wrapper | Settings panel → Tag |
| `<article>` | Self-contained content | Blog posts, news items, cards | Settings panel → Tag |
| `<aside>` | Sidebar content | Sidebars, related content | Settings panel → Tag |
| `<footer>` | Page footer | Footer component wrapper | Settings panel → Tag |
| `<figure>` | Media with caption | Images, diagrams, code blocks | Settings panel → Tag |
| `<figcaption>` | Caption for figure | Text describing a figure | Settings panel → Tag |
| `<address>` | Contact info | Contact details in footer | Settings panel → Tag |
| `<time>` | Date/time | Blog dates, event times | Requires custom HTML embed |
| `<blockquote>` | Quotation | Testimonial quotes, citations | Built-in Webflow element |
| `<div>` | Generic container | Default — when no semantic tag applies | Default in Webflow |
| `<span>` | Inline container | Inline text styling, icon wrappers | Built-in as "Text Span" |
| `<a>` | Hyperlink | Links, linked elements | Built-in link elements |
| `<button>` | Interactive button | Clickable actions (not navigation) | Settings panel → Tag |
| `<form>` | Form container | Webflow Form element | Automatic |
| `<label>` | Form label | Form field labels | Built-in in Webflow forms |
| `<input>` | Form input | Text fields, checkboxes, etc. | Built-in in Webflow forms |
| `<textarea>` | Multi-line text input | Comment fields, message fields | Built-in |
| `<select>` | Dropdown select | Dropdown form fields | Built-in |
| `<ul>` / `<ol>` | Lists | Unordered/ordered lists | Built-in list elements |
| `<li>` | List item | Items within lists | Automatic inside lists |
| `<h1>`–`<h6>` | Headings | Section headings (semantic hierarchy) | Built-in heading elements |
| `<p>` | Paragraph | Body text paragraphs | Built-in paragraph element |
| `<img>` | Image | All images | Built-in image element |
| `<video>` | Video | Background video, video embeds | Built-in video element |
| `<iframe>` | Embedded content | Maps, external embeds | Via Embed element |

### Setting HTML Tags in Webflow
1. Select the element in the Designer
2. Open the **Settings panel** (gear icon, or press D)
3. Look for the **"Tag"** dropdown
4. Select the appropriate HTML tag

**Not all elements show the Tag dropdown.** Div Blocks, Sections, Containers, and Headings show it. Some elements (images, videos) have fixed tags.

### Heading Hierarchy Rules
- **One H1 per page** (the main page title)
- **Don't skip levels:** H1 → H2 → H3, never H1 → H3
- **Heading level = document structure**, not visual size
- Use `heading-style-h*` classes to decouple visual size from semantic level
- Screen readers use heading hierarchy to navigate — skipping levels confuses them

---

## 11-21. Accessibility

### WCAG Compliance Levels
- **Level A:** Minimum (must-have)
- **Level AA:** Standard (recommended target for most sites)
- **Level AAA:** Enhanced (highest, not always achievable)

**Target Level AA** for all Client-First projects.

### Color Contrast Requirements (WCAG AA)
- **Normal text (< 18px or < 14px bold):** 4.5:1 contrast ratio minimum
- **Large text (≥ 18px or ≥ 14px bold):** 3:1 contrast ratio minimum
- **UI components and graphics:** 3:1 contrast ratio minimum
- Test with: WebAIM Contrast Checker, Chrome DevTools accessibility audit

### Focus States
Every interactive element must have a visible focus indicator:
- Links, buttons, form inputs, dropdowns, tabs
- Webflow adds default focus outlines; customize but don't remove them
- Use the `:focus-visible` state in Webflow's States dropdown (or via custom CSS)
- Minimum focus indicator: 2px solid outline with sufficient contrast

```css
/* In Global Styles embed */
*:focus-visible {
  outline: 2px solid var(--color--brand);
  outline-offset: 2px;
}
```

### Keyboard Navigation
- All interactive elements must be reachable via Tab key
- Tab order should follow visual reading order (left-to-right, top-to-bottom)
- Custom dropdowns/modals need `tabindex`, `role`, and keyboard event handling
- Escape key should close modals/dropdowns
- Enter/Space should activate buttons and links

### Screen Reader Considerations
- Use semantic HTML tags (screen readers use them for navigation)
- Add descriptive link text: "Read the case study" not "Click here"
- Hide decorative elements from screen readers: `aria-hidden="true"`
- Announce dynamic content changes: `aria-live="polite"` or `aria-live="assertive"`
- Label icon-only buttons: `aria-label="Open menu"`

### ARIA Attributes in Webflow
Add via **Settings panel → Custom Attributes:**
```
aria-label        → descriptive label for screen readers
aria-labelledby   → references another element's ID as the label
aria-describedby  → references another element for description
aria-hidden       → true/false, hides from screen readers
aria-expanded     → true/false, for collapsible content
aria-controls     → references the ID of the controlled element
aria-current      → "page" for current nav link
aria-live         → "polite"/"assertive" for dynamic updates
role              → "navigation", "banner", "main", "complementary", etc.
tabindex          → "0" (add to tab order), "-1" (programmatic focus only)
```

### Skip-to-Content Link
Add a visually hidden link at the top of every page that becomes visible on focus:
```html
<a href="#main-content" class="skip-link">Skip to content</a>
```
```css
.skip-link {
  position: absolute;
  top: -100%;
  left: 0;
  z-index: 9999;
  padding: 0.5rem 1rem;
  background: var(--color--brand);
  color: white;
}
.skip-link:focus {
  top: 0;
}
```
Add `id="main-content"` to the `main-wrapper` element.

### Form Accessibility
- Every input MUST have a `<label>` linked to it (Webflow does this by default)
- Required fields: add `aria-required="true"` custom attribute
- Error messages: associate with `aria-describedby` pointing to the error message element
- Use `autocomplete` attributes for common fields (name, email, address)
- Form validation messages should be announced to screen readers

### Image Alt Text Strategy
- **Informative images:** Describe the content: "Team photo of 5 employees in the office"
- **Decorative images:** Leave alt text EMPTY (`alt=""`) — not omitted, but empty
- **Functional images (icons in buttons):** Describe the function: "Search", "Close menu"
- **Complex images (charts, infographics):** Provide long description in nearby text or `aria-describedby`
- **CMS images:** Make alt text a required CMS field. Never let it be empty by default.

### Accessible Interactions
- Don't rely on hover alone (touchscreens don't hover) — provide click/tap alternatives
- Respect `prefers-reduced-motion` media query:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```
- Auto-playing animations should have a pause button
- Ensure animated content doesn't flash more than 3 times per second (seizure risk)
- Carousel/slider: provide prev/next buttons AND keyboard controls

### Testing Tools
- **axe DevTools** (browser extension) — automated accessibility audit
- **WAVE** (wave.webaim.org) — visual accessibility checker
- **Lighthouse** (Chrome DevTools) — includes accessibility score
- **Screen readers:** VoiceOver (Mac), NVDA (Windows), JAWS (Windows)
- **Keyboard-only testing:** Unplug mouse and navigate with Tab/Enter/Escape
- **Color contrast:** WebAIM Contrast Checker, Colour Contrast Analyser

---

## 22-23. Productivity Tips

### Client-First Productivity
- Start every project from the Client-First cloneable — don't build utility classes from scratch
- Use the Finsweet Extension to see Folders in the Styles panel
- Name section_ classes first to create the page sitemap in Navigator
- Style body tag typography and heading defaults before building components
- Set up the Global Styles embed early with project-wide custom CSS
- Use spacer blocks consistently — don't mix spacing methods randomly
- Audit classes periodically for orphans and inconsistencies

### Webflow Productivity
- **Quick search:** Press Cmd/Ctrl+K to search for any element, page, or setting
- **Navigator shortcuts:** Press Z to toggle Navigator panel
- **Styles panel:** Press S to toggle Styles panel
- **Settings panel:** Press D to toggle Settings panel
- **Add panel:** Press A to toggle Add panel
- **Preview mode:** Press Shift+Ctrl/Cmd+P for live preview
- **Undo/Redo:** Cmd/Ctrl+Z / Cmd/Ctrl+Shift+Z (works for style changes too)
- **Duplicate element:** Cmd/Ctrl+D
- **Copy/Paste styles:** Copy element → right-click → "Paste styles only"
- **Quick element wrap:** Select element → right-click → "Wrap with Div Block"
- **Keyboard shortcut for breakpoints:** 1=Base, 2=Large, 3=Medium, 4=Small, 5=Tiny

---

**Sources:** https://finsweet.com/client-first/docs/fluid-responsive, https://finsweet.com/client-first/docs/semantic-html-tags, https://finsweet.com/client-first/docs/accessibility, https://finsweet.com/client-first/docs/productivity-client-first, https://finsweet.com/client-first/docs/productivity-webflow
