# 05 — Webflow Designer & Platform: The Complete Reference

## Table of Contents
1. The Designer — Overview
2. Left Sidebar Panels
3. Right Sidebar Panels
4. Top Bar Controls
5. Canvas & Navigator
6. Elements Library — Every Element
7. Breakpoints — Complete Guide
8. Breakpoint Cascade Model
9. Styles Panel — Every Section
10. CSS Grid in Webflow
11. Flexbox in Webflow
12. Components (Symbols) — Complete Guide
13. Component Properties & Slots
14. Component Limitations
15. Page Types
16. Page Settings
17. Project Settings
18. Editor vs Designer
19. Collaboration & Multi-User
20. Autosave, Backups & Versioning
21. Code Export
22. Webflow AI Features
23. Component Canvas (2025)
24. GSAP Visual Timeline (2025)
25. Code Components / DevLink (2025)
26. Site Settings & Configuration

---

## 1. The Designer

Webflow Designer is a visual code editor — not a drag-and-drop page builder. It generates real HTML, CSS, and JS. Every visual action maps to web standards: adding a Div Block creates a `<div>`, adjusting padding changes CSS `padding`, toggling Flexbox sets `display: flex`.

**Key distinction from design tools (Figma/Sketch):** What you build in the Designer IS the actual website code. There's no handoff or translation step.

---

## 2. Left Sidebar Panels

### Add Panel (A)
The element library. Drag elements onto the canvas. Categories: Layout, Typography, Media, Forms, Components, and more (see section 6).

### Pages Panel (P)
Lists all pages: static pages, CMS template pages, utility pages (404, search results, password). Create, duplicate, delete, and reorder pages.

### CMS Panel
Manage CMS Collections: create collections, define fields, view items. Quick access to collection settings and items.

### Logic Panel (if enabled)
Build automation flows: triggers (form submit, user signup) → actions (send email, create CMS item, webhook).

### Assets Panel
Upload and manage all project assets: images, videos, documents, fonts. Assets are stored in Webflow's CDN. Drag from Assets panel onto the canvas.

### Components Panel
Lists all reusable components (formerly "Symbols"). Create, edit, and manage components. Drag onto pages to instantiate.

---

## 3. Right Sidebar Panels

### Styles Panel (S)
The CSS editor. Every CSS property accessible visually:
- **Selector:** Shows current class(es). Add/remove classes here.
- **Layout:** Display (block, flex, grid, inline-block, none), position, overflow, float
- **Spacing:** Margin and padding (all sides, visual box model)
- **Size:** Width, height, min/max width/height
- **Typography:** Font family, size, weight, height, spacing, color, alignment, decoration, transform
- **Backgrounds:** Background color, image, gradient, overlay, size, position, repeat
- **Borders:** Width, style, color, radius (per corner)
- **Effects:** Opacity, box-shadow, transform (translate, scale, rotate, skew), transition, filter (blur, brightness, contrast, etc.), backdrop-filter, mix-blend-mode, cursor
- **States:** Hover, Pressed, Focused, Visited, Focus-visible, Placeholder, Current (nav), Before, After

### Settings Panel (D)
Element-specific settings:
- **Tag:** Change the HTML tag (div → section, header, main, etc.)
- **ID:** Set element ID (for anchor links, JS targeting)
- **Custom Attributes:** Add data-* attributes, ARIA attributes, any key-value pairs
- **Conditional Visibility:** (In Collection Lists) Show/hide based on CMS field values
- **Link Settings:** For link elements — URL, page, section, email, phone, file
- **Form Settings:** For forms — name, action URL, redirect
- **Image Settings:** Src, alt text, loading (lazy/eager), srcset sizes

### Navigator Panel (Z)
The element tree — shows the DOM hierarchy of the current page. Drag to reorder elements. Double-click to rename (changes the Webflow label, not the class). Shows element tags and classes.

**In Client-First:** The Navigator is your page sitemap because of `section_[name]` classes.

### Interactions Panel (H)
Create and manage Webflow Interactions (IX2):
- **Element Triggers:** Click, Hover (mouse over/out), Scroll Into View, While Scrolling In View, Mouse Move Over Element
- **Page Triggers:** While Page is Scrolling, Page Load, Page Scrolling (legacy), Mouse Move In Viewport

---

## 4. Top Bar Controls

- **Preview mode:** See the live site without edit UI
- **Breakpoint selector:** Switch between device sizes
- **Publish button:** Publish to staging (.webflow.io) or production (custom domain)
- **Page selector:** Quick-switch between pages
- **Undo/Redo:** Full history
- **Canvas zoom:** Adjust zoom level

---

## 5-6. Elements Library — Every Element

### Layout Elements
| Element | HTML | Use |
|---|---|---|
| **Div Block** | `<div>` | Generic container — the most-used element |
| **Section** | `<section>` | Semantic section wrapper (auto full-width) |
| **Container** | `<div>` | Centered container with max-width (legacy — Client-First uses its own container classes instead) |
| **Columns** | `<div>` grid | Quick column layout (legacy — prefer Flexbox or CSS Grid) |
| **Grid** | CSS Grid | CSS Grid container |
| **V Flex** | Flexbox column | Vertical flex container |
| **H Flex** | Flexbox row | Horizontal flex container |
| **Quick Stack** | CSS Grid shortcut | Responsive stack layout |
| **List** | `<ul>`/`<ol>` + `<li>` | Ordered/unordered lists |
| **List Item** | `<li>` | Individual list item |
| **Link Block** | `<a>` | Clickable block-level link wrapper |

### Typography Elements
| Element | HTML | Use |
|---|---|---|
| **Heading** | `<h1>`–`<h6>` | Section headings |
| **Paragraph** | `<p>` | Body text |
| **Text Link** | `<a>` | Inline hyperlink |
| **Text Block** | `<div>` | Generic text container |
| **Block Quote** | `<blockquote>` | Quotations |
| **Rich Text** | `<div>` with nested | CMS-bound long-form content |
| **Text Span** | `<span>` | Inline styling wrapper |

### Media Elements
| Element | HTML | Use |
|---|---|---|
| **Image** | `<img>` | Standard image |
| **Video** | `<div>` wrapper | Self-hosted video |
| **YouTube/Vimeo** | `<iframe>` | Embedded video |
| **Lottie** | Custom | Lottie JSON animations |
| **Spline Scene** | Custom | 3D scenes from Spline |
| **Background Video** | `<video>` | Looping background video |

### Form Elements
| Element | HTML | Use |
|---|---|---|
| **Form Block** | `<form>` | Form container |
| **Input** | `<input>` | Text, email, password, tel, number |
| **Textarea** | `<textarea>` | Multi-line text input |
| **Select** | `<select>` | Dropdown |
| **Checkbox** | `<input type="checkbox">` | Toggle on/off |
| **Radio Button** | `<input type="radio">` | Single selection from group |
| **File Upload** | `<input type="file">` | File upload field |
| **Submit Button** | `<input type="submit">` | Form submission button |
| **reCAPTCHA** | Third-party | Spam protection |

### Other Elements
| Element | HTML | Use |
|---|---|---|
| **Embed** | Raw HTML | Custom code (HTML, CSS, JS) |
| **Lightbox** | Custom | Image/video lightbox overlay |
| **Navbar** | `<nav>` | Built-in responsive navigation |
| **Tabs** | Custom | Tabbed content interface |
| **Slider** | Custom | Image/content slider |
| **Dropdown** | Custom | Dropdown menu |
| **Map** | `<iframe>` | Google Maps embed |
| **Facebook/Twitter** | `<iframe>` | Social embeds |
| **Search** | `<form>` | Site search |
| **Collection List** | Custom | CMS-driven list |

---

## 7-8. Breakpoints

### All 7 Webflow Breakpoints

| Breakpoint | Width | Type |
|---|---|---|
| **1920px** | ≥ 1920px | Large desktop (add-on) |
| **1440px** | ≥ 1440px | Desktop large (add-on) |
| **1280px (Base)** | Default | **BASE BREAKPOINT** — start here |
| **991px** | ≤ 991px | Tablet |
| **767px** | ≤ 767px | Mobile Landscape |
| **478px** | ≤ 478px | Mobile Portrait |

**Note:** 1920px and 1440px are add-on breakpoints (upward). The base plus 3 downward breakpoints are the core set.

### Cascade Model (Critical to Understand)

Webflow uses a **desktop-first, cascading** model:

1. Styles set at the **base breakpoint (1280px)** cascade DOWN to all smaller breakpoints
2. Styles set at **tablet** cascade down to mobile landscape and mobile portrait
3. Styles set at **mobile landscape** cascade down to mobile portrait
4. Styles set at **mobile portrait** only apply to mobile portrait
5. Styles set at **1440px** cascade UP to 1920px
6. Styles set at **1920px** only apply at ≥1920px

**The rule:** Always start styling at the BASE breakpoint. Then make adjustments going DOWN (tablet → mobile landscape → mobile portrait). Only go UP if you need large-screen overrides.

**Inheritance indicator:** Blue label on a property = inherited from a wider breakpoint. Pink/orange label = set at this breakpoint.

**Removing overrides:** To reset a property at a smaller breakpoint back to the inherited value, right-click the property value → "Reset" or click the blue/orange dot.

### Breakpoint Strategy in Client-First
- Build the entire page at the base breakpoint first
- Then adjust at tablet (usually: stack columns, reduce spacing, smaller type)
- Then mobile landscape (further spacing/type reduction)
- Then mobile portrait (single column, minimum spacing, mobile-optimized)
- Use responsive visibility utilities (`hide-tablet`, `show-mobile-portrait`) for different content per device

---

## 9. Styles Panel Deep Dive

### States
Available states for styling: **None** (default), **Hover**, **Pressed** (active), **Focused**, **Focus-visible**, **Visited**, **Placeholder** (form inputs), **Current** (nav current page), **Before** (::before pseudo), **After** (::after pseudo), **Even/Odd** (Collection List items), **First/Last** (Collection List items).

**Combo class + state:** Style `button is-brand` in hover state = styles only the brand variant's hover.

### Transitions
Set CSS transitions on any class: property, duration, easing, delay. Applies to state changes (hover, focus). NOT the same as Interactions/IX2 — transitions are CSS-only.

---

## 10. CSS Grid in Webflow

Webflow provides a visual CSS Grid interface:
- Set `display: grid` on any element
- Define rows and columns (fixed, fr, auto, min/max)
- Set gap (row-gap, column-gap)
- Drag elements to position within the grid
- Use `grid-column` and `grid-row` for spanning
- Named areas NOT supported natively (use Embed CSS)
- Grid is responsive: change column count per breakpoint

**Client-First approach:** Create a custom class for the grid (e.g., `features_grid`) and configure grid properties. This allows responsive changes per breakpoint on the custom class.

---

## 11. Flexbox in Webflow

Webflow's primary layout tool. Set `display: flex` on any element:
- **Direction:** row, column, row-reverse, column-reverse
- **Justify (main axis):** start, center, end, space-between, space-around, space-evenly
- **Align (cross axis):** start, center, end, stretch, baseline
- **Wrap:** nowrap, wrap, wrap-reverse
- **Gap:** row-gap, column-gap (native gap support)
- **Child controls:** flex-grow, flex-shrink, flex-basis, align-self, order

**In Client-First:** Most layout uses Flexbox. Define flex properties on custom classes so they're responsive per breakpoint.

---

## 12-14. Components (Symbols)

### What Components Are
Reusable groups of elements. Edit one instance → all instances update. Used for: nav, footer, repeated cards, CTAs, any recurring pattern.

### Creating Components
1. Select element(s) → right-click → "Create Component"
2. Name the component descriptively (e.g., "Nav", "Footer", "CTA Banner")
3. Component appears in the Components panel and can be dragged onto any page

### Component Properties (2025+)
Components now support **properties** — configurable values per instance:
- **Text properties:** Override text content per instance
- **Image properties:** Override images per instance
- **Visibility properties:** Show/hide elements per instance
- **Link properties:** Override link URLs per instance

This lets you create a single "Card" component with different text/images per instance WITHOUT unlinking.

### Component Slots
Slots are placeholder areas within a component where unique content can be inserted per instance. The component structure stays consistent; slot content varies.

### Component Limitations
- Cannot nest components inside themselves (no recursion)
- No conditional logic within components
- Component overrides (unlinking) break the global connection — the element becomes independent
- Components cannot accept arbitrary child elements outside of defined slots
- No "component variants" (use combo classes instead)
- Rich Text inside components has limited override capabilities
- Changes to component structure affect ALL instances immediately — be careful
- Component Canvas (2025) provides a Figma-like interface for editing components in isolation

---

## 15-18. Page Types, Settings, Editor

### Page Types
- **Static pages:** Regular pages (home, about, contact, etc.)
- **CMS Template pages:** Auto-generated pages for each CMS collection item (blog template, case study template). One template per collection.
- **Utility pages:** 404 page, Search Results page, Password page
- **Folder pages:** Pages can be organized in folders for URL hierarchy (/blog/post-name)

### Page Settings
Per-page configuration:
- **Title tag** (for SEO)
- **Meta description**
- **Open Graph image/title/description** (social sharing)
- **Custom code** (Head and Footer, page-specific)
- **Password protection**
- **Slug** (URL path)
- **Search indexing** (noindex, nofollow)

### Editor vs Designer
- **Designer:** Full control — elements, styles, interactions, CMS structure, pages, settings. For developers.
- **Editor:** Content-only editing — text, images, CMS items. For clients/marketers. Cannot change structure or styles.
- **The legacy Editor is being retired August 4, 2026.** Transition to the new editing experience.

### Collaboration
- Real-time multi-user collaboration (2025+)
- Multiple designers can work on the same project simultaneously
- Role-based permissions (workspace-level)

---

## 19-26. Platform Features

### Autosave, Backups & Versioning
- **Autosave:** Every change saves automatically. No manual save needed.
- **Backups:** Created automatically. Also create manual backups at any time (Project Settings → Backups).
- **Restore:** Roll back to any backup point.
- **No git-style versioning.** No branching, no diffs. Backups are snapshots.

### Code Export
- Export HTML, CSS, JS files from Project Settings
- Exported code is clean, production-ready
- **Limitations:** CMS content not included in export (it's dynamic). Interactions may need adjustment. Form handling not included.
- **Use case:** Migrate away from Webflow, integrate into other platforms, or just review the generated code.

### Webflow AI (2025+)
- **AI Assistant:** Conversational partner for site tasks, content generation, SEO metadata
- **AI page scaffolding:** Generate page layouts from text prompts
- **AI content generation:** Generate copy for headings, paragraphs, meta descriptions
- **AI-powered Optimize:** Generate A/B test ideas and variation copy

### Component Canvas (2025)
A Figma-like interface for managing and building reusable components in isolation, separate from the page context.

### GSAP Visual Timeline (2025)
Webflow integrated GSAP, providing a visual timeline editor for advanced animations directly in the Designer. Goes beyond IX2 for complex animation sequences.

### Code Components / DevLink (2025)
Import React components from an external codebase into Webflow. Edit, localize, and optimize them like native Webflow elements. Available on CMS and Business Site plans.

### Site Settings
- **General:** Site name, favicon, webclip, default meta
- **SEO:** Global SEO settings, sitemap, robots.txt
- **Hosting:** Custom domains, SSL, CDN settings
- **Forms:** Form notification emails, integrations
- **Fonts:** Custom font uploads, Google Fonts
- **Integrations:** API tokens, webhooks, third-party connections
- **Backups:** Manual backup creation and restore
- **Custom Code:** Global Head and Footer code embeds
- **Publishing:** Staging and production domain management

---

**Sources:** Webflow University, Webflow Conf 2025 announcements, Webflow Help Center
