# 11 — Component Patterns & Recipes: The Complete Reference

Every pattern below includes: full Client-First class naming, complete element nesting structure, responsive considerations, interaction hooks, and Webflow-specific notes.

## Table of Contents
1. Navigation — Desktop + Mobile
2. Mega Menu Navigation
3. Hero Section — 5 Variants
4. Feature Grid / Bento Grid
5. Pricing Table
6. Testimonials — Slider, Grid, Single
7. FAQ Accordion
8. Blog — Listing + Detail + Sidebar
9. Portfolio / Case Study Cards
10. Team Grid
11. Contact Section + Form
12. Footer — Standard + Minimal
13. CTA Sections
14. Stats / Counter Section
15. Logo Wall / Client Logos
16. Tabbed Content
17. Modal / Popup
18. Timeline
19. Comparison Table
20. 404 Page
21. Cookie Banner
22. Announcement Bar
23. Sidebar Navigation
24. Breadcrumbs
25. Pagination Patterns

---

## 1. Navigation — Desktop + Mobile

### Structure
```
nav_component (<header> tag, Component)
  padding-global
    nav_wrapper (Flexbox row, justify: space-between, align: center)
      nav_logo-link (Link Block → homepage)
        nav_logo-image (Image)
      nav_menu (Flexbox row, gap)
        nav_link ("Home") → nav_link is-active (current page)
        nav_link ("About")
        nav_link ("Services")
        nav_dropdown (Div, position: relative)
          nav_dropdown-toggle (Flexbox row, align: center)
            nav_dropdown-text ("Resources")
            nav_dropdown-icon (Icon, rotates on open)
          nav_dropdown-list (position: absolute, display: none → is-open)
            nav_dropdown-link ("Blog")
            nav_dropdown-link ("Help Center")
            nav_dropdown-link ("Documentation")
        nav_link ("Contact")
      nav_button-wrapper (Flexbox row, gap)
        button is-outline ("Log In")
        button is-brand ("Get Started")
      nav_mobile-trigger (display:none on desktop, show-tablet)
        nav_hamburger-line (×3 — animate to X)
  nav_mobile-menu (position: fixed, full-screen, display:none → is-open)
    nav_mobile-menu-wrapper (padding, flex column)
      nav_mobile-link ("Home")
      nav_mobile-link ("About")
      nav_mobile-link ("Services")
      nav_mobile-link ("Resources")
      nav_mobile-link ("Contact")
      spacer-large
      button is-brand ("Get Started")
```

### Responsive
- Desktop: horizontal menu, all links visible
- Tablet: hide nav_menu + nav_button-wrapper, show nav_mobile-trigger
- Mobile: full-screen mobile menu overlay with nav_mobile-menu

### Interactions
- `nav_mobile-trigger_click` → toggle `is-open` on nav_mobile-menu + `is-active` on trigger
- `nav_dropdown-toggle_hover` or `_click` → toggle `is-open` on nav_dropdown-list
- Scroll → add `is-scrolled` to nav_component (smaller padding, background opacity)

### Custom CSS
```css
/* Sticky nav */
.nav_component { position: sticky; top: 0; z-index: 999; transition: all 0.3s ease; }
.nav_component.is-scrolled { padding-top: 0.5rem; padding-bottom: 0.5rem; background: rgba(255,255,255,0.95); backdrop-filter: blur(12px); box-shadow: 0 1px 3px rgba(0,0,0,0.05); }
```

---

## 2. Mega Menu

```
nav_megamenu (position: absolute, full-width, display: none → is-open)
  padding-global
    container-large
      nav_megamenu-grid (CSS Grid, 3-4 columns)
        nav_megamenu-column
          nav_megamenu-heading ("Products")
          nav_megamenu-link (Link Block)
            nav_megamenu-icon
            nav_megamenu-link-content
              nav_megamenu-link-title
              nav_megamenu-link-description
        nav_megamenu-column
          [same pattern]
        nav_megamenu-featured (spans 1 column, different background)
          nav_megamenu-featured-image
          nav_megamenu-featured-title
          nav_megamenu-featured-link
```

---

## 3. Hero Sections — 5 Variants

### Variant 1: Split (Text Left + Image Right)
```
section_hero
  padding-global + padding-section-large
    container-large
      hero_grid (CSS Grid or Flexbox, 2 columns, 50/50)
        hero_content (align: center vertically)
          hero_badge ("New Feature" — small pill/tag)
          spacer-small
          hero_heading (H1)
          spacer-medium
          hero_description (Paragraph, text-size-large)
          spacer-large
          hero_button-wrapper (Flexbox row, gap)
            button is-brand ("Get Started")
            button is-outline ("Watch Demo")
        hero_image-wrapper
          hero_image (full-width responsive image)
```

### Variant 2: Centered (Text Center + Image Below)
```
section_hero
  padding-global + padding-section-large
    container-medium
      hero_content (text-align-center)
        hero_heading (H1, text-size-xxlarge)
        spacer-medium
        hero_description (max-width-medium, align-center)
        spacer-large
        hero_button-wrapper (justify: center)
          button is-brand
          button is-outline
    container-large
      spacer-xlarge
      hero_image-wrapper (max-width-full, border-radius)
        hero_image
```

### Variant 3: Background Image / Video
```
section_hero (position: relative, min-height: 90vh)
  hero_background-media (position: absolute, inset: 0, z-index: 1)
    hero_background-video (Background Video element, or Image)
    hero_background-overlay (position: absolute, inset: 0, background: rgba(0,0,0,0.5))
  padding-global + padding-section-large (position: relative, z-index: 2)
    container-medium
      hero_content (text-align-center, text-color-white)
        hero_heading
        spacer-medium
        hero_description
        spacer-large
        hero_button-wrapper
```

### Variant 4: With Form (Lead Capture)
```
section_hero
  padding-global + padding-section-large
    container-large
      hero_grid (2 columns)
        hero_content
          [heading, description, social proof]
        hero_form-wrapper (background, padding, border-radius, shadow)
          hero_form-heading
          form_component (Webflow Form)
            [form fields]
            button is-brand ("Start Free Trial")
          hero_form-note (text-size-tiny, text-color-secondary)
```

### Variant 5: Animated / Interactive
```
section_hero
  padding-global + padding-section-large
    container-large
      hero_content
        hero_heading (data-animate="text-reveal")
        hero_description (data-animate="fade-up")
        hero_button-wrapper (data-animate="fade-up", data-delay="0.2")
      hero_visual-wrapper (data-animate="fade-up", data-delay="0.4")
        [Lottie animation, 3D Spline scene, or animated illustration]
```

---

## 4. Feature Grid / Bento Grid

```
section_features
  padding-global + padding-section-large
    container-large
      features_header (text-align-center, max-width-medium, align-center)
        features_eyebrow (text-size-small, text-color-brand, text-weight-semibold)
        spacer-small
        features_heading (H2)
        spacer-medium
        features_description
      spacer-xxlarge
      features_grid (CSS Grid: 3 columns desktop, 2 tablet, 1 mobile, gap)
        features_item (padding, background, border-radius)
          features_icon-wrapper (width, height, background-color, border-radius, flex center)
            features_icon (Image or SVG)
          spacer-medium
          features_item-heading (H3, text-size-large)
          spacer-small
          features_item-description (text-color-secondary)
          spacer-medium
          features_item-link (text-style-link, "Learn more →")
```

### Bento Grid Variant (mixed sizes)
```
features_bento-grid (CSS Grid: 4 columns, auto rows)
  features_bento-item (grid-column: span 2, grid-row: span 2) ← large featured card
  features_bento-item (grid-column: span 2) ← standard card
  features_bento-item (grid-column: span 1) ← small card
  features_bento-item (grid-column: span 1) ← small card
  features_bento-item (grid-column: span 4) ← full-width card
```

---

## 5. Pricing Table

```
section_pricing
  padding-global + padding-section-large
    container-large
      pricing_header (text-align-center)
        pricing_heading (H2)
        spacer-medium
        pricing_toggle-wrapper (Flexbox, align: center) ← monthly/annual toggle
          pricing_toggle-label ("Monthly")
          pricing_toggle-switch (custom toggle element, data-toggle="billing")
          pricing_toggle-label ("Annual")
          pricing_toggle-badge ("Save 20%")
      spacer-xxlarge
      pricing_grid (CSS Grid: 3 columns, gap)
        pricing_card
          pricing_plan-name (text-size-large, text-weight-semibold)
          spacer-small
          pricing_description (text-color-secondary)
          spacer-large
          pricing_price-wrapper (Flexbox, align: baseline)
            pricing_currency ("$")
            pricing_amount (text-size-xxlarge, text-weight-bold, data-monthly="29" data-annual="24")
            pricing_period ("/month")
          spacer-large
          button is-outline ("Get Started")
          spacer-large
          pricing_divider
          spacer-large
          pricing_feature-list
            pricing_feature-item (Flexbox row, gap)
              pricing_feature-icon (checkmark)
              pricing_feature-text
            [repeat]
        pricing_card is-featured (highlighted — border, shadow, or different bg)
          pricing_badge ("Most Popular")
          [same inner structure]
          button is-brand ("Get Started") ← primary CTA for featured plan
        pricing_card
          [same structure]
```

### Pricing Toggle JS
```javascript
document.addEventListener('DOMContentLoaded', function() {
  const toggle = document.querySelector('[data-toggle="billing"]');
  const amounts = document.querySelectorAll('[data-monthly]');
  toggle.addEventListener('click', function() {
    const isAnnual = this.classList.toggle('is-annual');
    amounts.forEach(function(el) {
      el.textContent = isAnnual ? el.dataset.annual : el.dataset.monthly;
    });
  });
});
```

---

## 6. Testimonials

### Slider Variant
```
section_testimonials
  padding-global + padding-section-large
    container-large
      testimonials_heading (H2)
      spacer-xxlarge
      testimonials_slider (Webflow Slider or Swiper.js)
        testimonials_slide
          testimonials_card (padding, background, border-radius)
            testimonials_stars (star rating images/SVGs)
            spacer-medium
            testimonials_quote (text-size-large, text-style-italic)
            spacer-large
            testimonials_author-wrapper (Flexbox row, gap)
              testimonials_author-image (circle, 48px)
              testimonials_author-info
                testimonials_author-name (text-weight-semibold)
                testimonials_author-role (text-color-secondary)
```

### Grid Variant (3 column masonry-style)
```
testimonials_grid (CSS Grid: 3 columns, gap)
  testimonials_card [repeat with varying content lengths]
```

---

## 7. FAQ Accordion

```
section_faq
  padding-global + padding-section-large
    container-medium
      faq_header (text-align-center)
        faq_heading (H2)
        spacer-medium
        faq_description
      spacer-xxlarge
      faq_list
        faq_item (border-bottom)
          faq_question-wrapper (Flexbox row, justify: space-between, cursor: pointer)
            faq_question-text (H3, text-size-medium)
            faq_icon (+ or chevron, rotates on open)
          faq_answer-wrapper (overflow: hidden, height: 0 → auto)
            faq_answer-text (padding-top, padding-bottom)
        faq_item [repeat]
```

### Interaction
- `faq_question-wrapper_click` → toggle `is-open` on parent `faq_item`
- Animate: `faq_answer-wrapper` height 0 → auto (or use max-height transition)
- Rotate `faq_icon` 45deg (+ to ×) or 180deg (chevron flip)

### Finsweet Accordion Alternative
```
fs-accordion-element="group"     → on faq_list
fs-accordion-element="trigger"   → on faq_question-wrapper
fs-accordion-element="content"   → on faq_answer-wrapper
fs-accordion-open="false"        → closed by default
fs-accordion-singleopen="true"   → only one open at a time
```

---

## 8. Blog — Listing + Detail

### Listing Page
```
section_blog-list
  padding-global + padding-section-large
    container-large
      blog-list_header (Flexbox row, justify: space-between)
        blog-list_heading (H1)
        blog-list_filter-wrapper
          [Finsweet CMS Filter checkboxes/dropdowns for categories]
      spacer-xxlarge
      blog-list_grid (CSS Grid: 3 columns, gap)
        Collection List (source: Blog Posts, sort: Date DESC)
          blog-list_item (Link Block → template page)
            blog-list_image-wrapper (overflow: hidden, border-radius)
              blog-list_image (CMS image, hover: scale 1.05)
            spacer-medium
            blog-list_meta (Flexbox row, gap, text-size-small, text-color-secondary)
              blog-list_category (CMS reference → Category name)
              blog-list_date (CMS date field)
              blog-list_read-time (CMS number field)
            spacer-small
            blog-list_title (H3, CMS name field)
            spacer-small
            blog-list_excerpt (CMS plain text, 2-3 lines, text-color-secondary)
      spacer-xxlarge
      [Pagination or fs-cmsload Load More button]
```

### Detail Page (CMS Template)
```
page-wrapper
  [nav]
  main-wrapper
    section_blog-header
      padding-global + padding-section-large
        container-medium
          blog-post_breadcrumbs
            [Home > Blog > Category > Post Title]
          spacer-large
          blog-post_category (CMS reference, badge style)
          spacer-small
          blog-post_title (H1, CMS name)
          spacer-medium
          blog-post_meta (Flexbox row, gap)
            blog-post_author-wrapper (Flexbox row, gap)
              blog-post_author-image (CMS ref → Team Members → image)
              blog-post_author-name (CMS ref → name)
            blog-post_date
            blog-post_read-time
          spacer-xlarge
          blog-post_featured-image (CMS image, full-width, border-radius)
    section_blog-content
      padding-global + padding-section-medium
        container-small
          blog-post_body (Rich Text, CMS rich text field)
    section_blog-author
      padding-global + padding-section-medium
        container-small
          blog-post_author-bio-wrapper (Flexbox row, gap, padding, background)
            blog-post_author-bio-image
            blog-post_author-bio-content
              blog-post_author-bio-name
              blog-post_author-bio-text
    section_related-posts
      padding-global + padding-section-large
        container-large
          blog-related_heading (H2, "Related Posts")
          spacer-xlarge
          blog-related_grid (3 columns)
            Collection List (source: Blog Posts, filter: same category, exclude current, limit 3)
              [same card pattern as listing]
  [footer]
```

---

## 9. Portfolio / Case Study

```
section_portfolio
  padding-global + padding-section-large
    container-large
      portfolio-list_grid (CSS Grid: 2 columns, gap)
        Collection List
          portfolio-list_item (Link Block, position: relative, overflow: hidden, aspect-ratio)
            portfolio-list_image (CMS image, object-fit: cover)
            portfolio-list_overlay (position: absolute, inset: 0, gradient, opacity 0 → 1 on hover)
              portfolio-list_content (position: absolute, bottom, padding)
                portfolio-list_category (CMS reference, text-color-white)
                portfolio-list_title (H3, text-color-white, CMS name)
```

---

## 10-25. Additional Patterns (Quick Reference)

### Team Grid
Same pattern as blog listing but with `team-list_` prefix. Headshot-image, name, role, social links. Grid: 4 columns desktop → 2 tablet → 1 mobile.

### Contact + Form
Split layout: left side has heading, description, contact details (email, phone, address, map). Right side has Webflow form with `form_` prefixed classes. Use `form_field-wrapper` for label+input pairs.

### Footer
Two common patterns:
- **Standard:** 4-column grid (logo+description, Links Col 1, Links Col 2, Newsletter). Bottom bar with copyright + legal links.
- **Minimal:** Single row with logo, horizontal link list, social icons. Copyright below.

### CTA Section
Centered content with heading, description, button(s). Often with distinct background color (`section-style-dark` or brand background). Pattern: `cta_` prefix.

### Stats / Counters
Grid of 3-4 stat items. Each: large number (animated count-up via JS), label text, optional icon. `stats_` prefix.

### Logo Wall
Horizontal row of greyscale client logos. Options: static grid, CSS marquee animation, or Swiper.js infinite loop. `logos_` prefix. Use `filter: grayscale(1)` → `grayscale(0)` on hover.

### Tabbed Content
Webflow Tabs element or Finsweet Tabs attribute. `tabs_` prefix. Tab buttons + tab content panels. Active state with `is-active` combo class.

### Modal / Popup
Fixed overlay with centered content card. Trigger via button click. Close via X button, overlay click, Escape key. `modal_` prefix. Use `fs-modal` attributes or custom JS. Add `aria-modal="true"`, `role="dialog"`, `aria-labelledby`.

### Timeline
Vertical line with alternating left/right content cards. `timeline_` prefix. Use Flexbox column with alternating `is-left`/`is-right` combo classes. Responsive: stack to single column on mobile.

### Comparison Table
Horizontal scroll on mobile. `comparison_` prefix. CSS Grid with fixed first column (feature names) and scrollable plan columns. Checkmarks and X marks for feature availability.

### 404 Page
Full-screen centered layout. Heading ("Page not found"), description, button ("Go Home"). Optional illustration. Keep it simple and on-brand.

### Cookie Banner
Fixed bottom bar or corner card. `cookie_` prefix. Accept/Decline buttons. Uses `display: none` → `display: flex` via JS on first visit. Store consent in cookie.

### Announcement Bar
Fixed top bar above nav. `announcement_` prefix. Dismiss button stores preference. Text with optional CTA link. Use `is-hidden` class on dismiss.

### Breadcrumbs
Horizontal list of links: Home > Category > Current Page. `breadcrumbs_` prefix. Use structured data (BreadcrumbList schema) for SEO.

### Pagination
Standard: Previous / 1 / 2 / 3 / ... / Next with `pagination_` prefix. Active page: `is-current` combo. For CMS: use native Webflow pagination or Finsweet CMS Load.

---

## Universal Responsive Rules for All Components

1. **Desktop (base):** Full layout as designed
2. **Tablet (≤991px):** Reduce columns (3→2, 4→2), reduce spacing, hide secondary elements
3. **Mobile Landscape (≤767px):** Further reduce columns (2→1), stack horizontal layouts vertically
4. **Mobile Portrait (≤478px):** Single column everything, minimum spacing, larger touch targets (min 44×44px), hide decorative elements

## Universal Interaction Hooks

Add `data-animate` attributes for GSAP/scroll animations:
```
data-animate="fade-up"     → y:40, opacity:0 → visible
data-animate="fade-in"     → opacity:0 → 1
data-animate="slide-left"  → x:-40, opacity:0 → visible
data-animate="slide-right" → x:40, opacity:0 → visible
data-animate="scale-in"    → scale:0.9, opacity:0 → visible
data-animate="stagger"     → staggered children animation
data-animate="text-reveal" → SplitType character reveal
data-animate="parallax"    → parallax scroll effect
data-delay="0.2"           → delay before animation
data-speed="0.5"           → parallax speed multiplier
```
