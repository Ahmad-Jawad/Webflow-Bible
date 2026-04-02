# 01 — Client-First Classes: The Complete Reference

## Table of Contents
1. Philosophy of Client-First Naming
2. The Four Class Types
3. Utility Classes — Deep Dive
4. Custom Classes — Deep Dive
5. Global Classes — Deep Dive
6. Combo Classes — Deep Dive
7. The Underscore System
8. The `is-` Prefix System
9. Deep Stacking — Why It's Banned & What to Do Instead
10. Naming Convention — Complete Rules
11. General-to-Specific Word Order
12. Keywords & Searchability
13. When to Use Utility vs Custom
14. Custom Class Benefits (Webflow-Specific Arguments)
15. Working with Clients
16. Responsive Class Updates
17. Class Audit Checklist
18. Common Naming Mistakes
19. Complete Naming Examples Library

---

## 1. Philosophy of Client-First Naming

The core belief: **every class name should be self-documenting.** A developer, client, or marketer should be able to read a class name and know what it does — even if they've never seen Client-First before.

This means:
- No abbreviations ever: `background-color-primary` not `bg-clr-pri`
- No shorthand: `margin-bottom` not `mb`, `text-weight-bold` not `tw-b`
- No cryptic codes: `text-size-large` not `ts-lg` or `f-24`
- Names describe purpose, not specific CSS values: `text-size-large` not `text-size-24px`
- Names answer: "What is this class doing?" and "What is its purpose?"

The naming system doubles as documentation. A new developer entering the project should understand the architecture from the class names alone.

---

## 2. The Four Class Types

Client-First defines four types of classes. Understanding the distinction between them is fundamental.

### Type 1: Utility Class
A class with a specific combination of CSS properties intended for global use across the entire project.

**Identifying feature:** No underscore in the name.

**Examples:** `margin-large`, `text-size-medium`, `background-color-primary`, `display-none`, `text-align-center`, `hide-tablet`, `overflow-hidden`

**Nature:** All utility classes are global by definition. They exist to provide consistent, reusable styles anywhere in the project.

### Type 2: Custom Class
A class created for a specific component, page, grouping of elements, or single element.

**Identifying feature:** Contains an underscore separating the component/folder name from the element descriptor.

**Examples:** `header_background-layer`, `testimonial-slider_headshot`, `team-list_headshot-wrapper`, `blog-card_image`, `pricing-table_feature-row`

**Nature:** Custom classes are the workhorse of Client-First projects. Most elements in a project will have custom classes. They provide freedom to style individual elements without affecting anything else.

### Type 3: Global Class
A classification (not a separate type) that can apply to both utility and custom classes. A global class is any class intended for use across the entire project.

**All utility classes are global.** But custom classes can also be global:
- `faq_item` — used in every FAQ section across the site
- `header_content` — used on the header component on every page
- `card_wrapper` — a reusable card layout used in multiple sections

**Key distinction:** A custom class becomes "global" when it's intentionally reused site-wide, not when it happens to appear in multiple places.

### Type 4: Combo Class
A variant of a base class. Inherits all styles from the base class and adds or overrides specific properties.

**Identifying feature:** Uses the `is-` prefix.

**Examples:** `button is-brand`, `button is-outline`, `button is-small`, `section_header is-home`, `card_wrapper is-featured`

**Nature:** The `is-` class only works when combined with its base class. It cannot be used alone.

---

## 3. Utility Classes — Deep Dive

### What Makes a Good Utility Class

A utility class should be:
- **Simple** — controls one CSS concern (size, color, visibility, spacing)
- **Powerful** — changing its value cascades across every instance in the project
- **Meaningful** — provides genuine organizational or management value
- **Named clearly** — reads like English: `text-color-white`, `padding-section-large`

### The Client-First Cloneable Utility Classes

The following utility class systems ship with the Client-First cloneable. These are starting points — add, remove, or modify as needed per project.

**Structure utilities:**
- `page-wrapper` — outermost page div
- `main-wrapper` — `<main>` tag wrapper
- `padding-global` — site-wide horizontal padding
- `padding-section-small` / `padding-section-medium` / `padding-section-large` — vertical section spacing
- `container-small` / `container-medium` / `container-large` — max-width containers

**Spacing utilities (spacer system):**
- `spacer-xxsmall` / `spacer-xsmall` / `spacer-small` / `spacer-medium` / `spacer-large` / `spacer-xlarge` / `spacer-xxlarge` / `spacer-huge` / `spacer-xhuge`

**Spacing utilities (margin/padding direction + size combo):**
- Direction classes: `margin-top`, `margin-bottom`, `margin-left`, `margin-right`, `padding-top`, `padding-bottom`, `padding-left`, `padding-right`
- Size combo classes: `padding-xsmall`, `padding-small`, `padding-medium`, `padding-large`, `padding-xlarge`, `padding-xxlarge`
- Combined usage: `margin-bottom margin-medium` (base + combo)

**Typography utilities:**
- Size: `text-size-tiny`, `text-size-small`, `text-size-medium`, `text-size-regular`, `text-size-large`, `text-size-xlarge`, `text-size-xxlarge`
- Weight: `text-weight-light`, `text-weight-normal`, `text-weight-medium`, `text-weight-semibold`, `text-weight-bold`, `text-weight-xbold`
- Style: `text-style-italic`, `text-style-strikethrough`, `text-style-nowrap`, `text-style-link`
- Color: `text-color-primary`, `text-color-secondary`, `text-color-tertiary`, `text-color-white`, `text-color-brand`
- Alignment: `text-align-left`, `text-align-center`, `text-align-right`
- Heading style switch: `heading-style-h1` through `heading-style-h6` (apply to any heading to visually match a different heading level while keeping semantic tag)
- Rich text: `text-rich-color` (for Rich Text element color overrides)

**Color utilities:**
- `background-color-primary`, `background-color-secondary`, `background-color-tertiary`, `background-color-brand`, `background-color-white`, `background-color-black`

**Layout/Display utilities:**
- `display-none` — hides element
- `overflow-hidden`, `overflow-visible`, `overflow-auto`
- `position-relative`, `position-absolute`, `position-fixed`, `position-sticky`
- `z-index-1`, `z-index-2`, `z-index-3` (avoid higher unless necessary)
- `pointer-events-none`, `pointer-events-auto`

**Sizing utilities:**
- `max-width-full`, `max-width-xlarge`, `max-width-large`, `max-width-medium`, `max-width-small`, `max-width-xsmall`, `max-width-xxsmall`
- `width-full` (width: 100%)
- `align-center` (margin-left/right: auto for centering)

**Visibility utilities:**
- `hide-tablet` — display:none from tablet breakpoint down
- `hide-mobile-landscape` — display:none from mobile landscape down
- `hide-mobile-portrait` — display:none on mobile portrait only
- `show-tablet` — display:block from tablet down (hidden on desktop)
- `show-mobile-landscape`, `show-mobile-portrait`

**Section style utilities:**
- `section-style-dark` — applies dark background + light text colors as a combo on section_ classes

### Creating New Utility Classes

You can and should create utility classes specific to your project. Rules:
- No underscore (utility classes never have underscores)
- General-to-specific naming
- Must provide genuine site-wide value (don't create one-off utility classes)
- Document in project style guide if creating many

---

## 4. Custom Classes — Deep Dive

### Why Custom Classes Are the Default in Client-First

Unlike traditional CSS development where utility classes reduce hand-written CSS, **Webflow has the Styles panel** — creating custom CSS is fast and visual. The Styles panel is the primary speed advantage of Webflow, and custom classes take full advantage of it.

**Speed:** Creating a custom class in the Styles panel (click, type name, adjust visual properties) is faster than finding and stacking the right combination of utility classes.

**Safety:** Editing a custom class affects only that element/component. Editing a utility class affects the entire project — one wrong change cascades everywhere.

**Responsive flexibility:** Custom classes can be freely adjusted at any breakpoint. With utility classes, responsive overrides require additional variant classes or messy workarounds.

**Client friendliness:** Clients make "random" requests — "make this bigger", "change this color only here", "move this on mobile." Custom classes absorb these one-off requests cleanly. Utility classes often can't accommodate them without creating new classes anyway.

### When to Create a Custom Class

Create a custom class when:
- The element has unique styling not covered by utility classes
- You need responsive flexibility specific to this element
- The element is part of a component/section with its own identity
- Using utility classes would require 3+ stacked classes
- The client might request unique changes to this element
- The styling is specific to this instance and shouldn't affect the rest of the project

### Custom Class Naming Format

```
[component-or-section]_[element-descriptor]
```

The underscore separates the **folder/component group** from the **element name**.

**Single-level folder:**
```
header_logo
header_nav-link
header_menu-button
header_menu-overlay
```

**Two-level folder (for large projects):**
```
nav_primary_logo-wrapper
nav_primary_link
nav_secondary_dropdown-toggle
nav_secondary_dropdown-content
```

**The element descriptor** should describe what the element IS or what it DOES:
- `_wrapper` — wraps other elements
- `_content` — contains content
- `_image` — an image
- `_icon` — an icon
- `_link` — a link
- `_text` — a text element
- `_background` — a background element
- `_overlay` — an overlay
- `_grid` — a grid layout
- `_list` — a list container
- `_item` — an item in a list
- `_row` — a row in a layout
- `_column` — a column in a layout
- `_heading` — a heading
- `_description` — descriptive text
- `_label` — a label
- `_badge` — a badge/tag
- `_divider` — a visual divider
- `_spacer` — a spacing element
- `_trigger` — an interaction trigger element
- `_animation` — an element used for animation purposes

---

## 5. Global Classes — Deep Dive

### What Makes a Class "Global"

A class is global when it's **intentionally designed for site-wide reuse.** This is a design decision, not an accident.

**All utility classes are global by nature.** They describe global CSS properties.

**Custom classes become global by intent:**
- `faq_item` → used across all FAQ sections on every page
- `header_content` → used in the header component that appears on every page
- `card_wrapper` → a reusable card layout used in blog, team, portfolio sections
- `button` → the global button base class

### Benefits of Global Classes

1. **Global management:** Change one value, update every instance site-wide. Example: update `container-large` max-width from 80rem to 75rem — every page updates.

2. **Faster builds:** Reusable classes reduce the number of unique classes to create.

3. **Consistency:** Enforces visual consistency by ensuring repeated elements share the same styles.

4. **Workflow speed:** Searchable in the Styles panel by typing the prefix.

### Rules for Global Classes

- A global class should be **simple, powerful, and meaningful**
- Don't make a class global unless it genuinely serves site-wide
- Test global class changes across the project before pushing live (one change affects everything)
- When editing global classes, use Webflow's "X instances" indicator to understand the blast radius

---

## 6. Combo Classes — Deep Dive

### How Combo Classes Work

A combo class is a class added ON TOP of a base class. It inherits all styles from the base and adds/overrides specific properties.

**The base class** is the first class in the stack. It defines the default styles.

**The combo class** uses the `is-` prefix and creates a variant.

```
Base: button
  → button is-brand (brand color variant)
  → button is-outline (outline variant)
  → button is-small (size variant)
  → button is-large (size variant)
  → button is-disabled (disabled state)
```

```
Base: section_header
  → section_header is-home (home page variant)
  → section_header is-dark (dark background variant)
```

### Rules for Combo Classes

1. **The `is-` class ONLY works combined with its base.** It should never be used alone.
2. **Maximum 1 combo class on top of a base.** Don't stack: `button is-brand is-large` — this is deep stacking. Instead, create `button is-brand-large` or handle sizing differently.
3. **Combo classes are for variants, not for building styles.** The base class should do most of the work. The combo class makes minor adjustments.
4. **Keep combo classes lightweight.** They should override 1–3 properties, not rebuild the entire element.

### Common Combo Class Patterns

**Color variants:**
```
button is-brand
button is-secondary
button is-white
section_cta is-dark
card_wrapper is-highlighted
```

**Size variants:**
```
button is-small
button is-large
container-large is-narrow
spacer-large is-tablet (responsive override)
```

**State variants:**
```
nav_link is-active
tab_button is-current
card_wrapper is-featured
form_field is-error
```

**Page-specific variants:**
```
section_hero is-home
section_header is-about
footer_wrapper is-minimal
```

---

## 7. The Underscore System

The underscore `_` is the most important character in Client-First naming. It serves two purposes:

### Purpose 1: Separates Component from Element
```
[component]_[element]
header_logo
blog-card_title
testimonial-slider_headshot
```

### Purpose 2: Creates Folders in the Styles Panel
The Finsweet Extension reads the underscore and groups all classes sharing a prefix into a virtual folder.

```
header_logo         → goes into "header" folder
header_nav-link     → goes into "header" folder
header_menu-button  → goes into "header" folder

blog-card_title     → goes into "blog-card" folder
blog-card_image     → goes into "blog-card" folder
```

### Rules
- **Custom classes always have underscores.**
- **Utility classes never have underscores.**
- You can nest folders with multiple underscores: `nav_primary_logo` creates nav → primary → logo
- Don't go deeper than 2 levels of nesting (3 underscores) — it gets unwieldy
- Everything before the LAST underscore is the folder path; everything after is the element name

---

## 8. The `is-` Prefix System

The `is-` prefix signals a combo class — a variant applied on top of a base class.

**When to use `is-`:**
- Color variants: `is-brand`, `is-dark`, `is-light`, `is-white`
- Size variants: `is-small`, `is-large`, `is-narrow`, `is-wide`
- State variants: `is-active`, `is-current`, `is-open`, `is-closed`, `is-disabled`, `is-error`, `is-success`
- Page variants: `is-home`, `is-about`, `is-blog`
- Layout variants: `is-reversed`, `is-centered`, `is-stacked`
- Visibility: `is-hidden`, `is-visible`

**The `is-` class is never used alone.** It always requires a base class before it.

---

## 9. Deep Stacking — Why It's Banned

> **Deep stacking** = putting 4+ classes on a single element.

Client-First prohibits deep stacking. Here is exactly why, with Webflow-specific reasoning:

### Problem 1: Cannot reorder classes in Webflow Designer
Webflow's Styles panel shows stacked classes in a fixed order. You cannot drag to reorder them. If you need to change a class in the middle of the stack, you must remove every class after it first, make your change, then re-add them all. This is slow and error-prone.

### Problem 2: Gets worse at lower breakpoints
At tablet/mobile breakpoints, editing control is even more limited. Removing and re-adding classes at a specific breakpoint can unintentionally reset styles at other breakpoints.

### Problem 3: Slows down workflow
Every class add/remove is a manual step. Deep stacking turns simple edits into multi-step procedures.

### Problem 4: Increases learning curve
New developers must understand what each stacked class does and how they interact. A single well-named custom class is self-documenting.

### Problem 5: CSS savings are negligible
The argument for utility stacking is smaller CSS file size from shared properties. In practice, the savings are minimal and not worth the workflow cost in Webflow.

### The Alternative
Instead of: `background-absolute` + `fit-size` + `opacity-low` + `pointer-events-none`

Create: `services-item_background-texture`

One class. Self-documenting name. Easy to edit. Easy to make responsive. No stacking problems.

**Rule of thumb:** If you're about to put a 4th class on an element, create a custom class instead.

---

## 10. Naming Convention — Complete Rules

1. **No abbreviations.** Full words always.
2. **Lowercase only.** Never camelCase or PascalCase.
3. **Dashes between words** within a segment: `background-color` not `backgroundcolor`
4. **Underscore between folder/component and element:** `header_logo` not `header-logo` (the dash version has no folder)
5. **General → specific word order:** `text-size-large` not `large-text-size`
6. **Be descriptive.** Answer: "What does this class do?"
7. **Names should be readable as English:** "header logo", "team list headshot wrapper", "text size large"
8. **No CSS values in names:** `text-size-large` not `text-size-24px` or `font-1-5rem`
9. **Plural for collections/lists:** `team-list_`, `blog-list_`, `testimonials_`
10. **Singular for individual items:** `team-list_item`, `blog-card_image`

---

## 11. General-to-Specific Word Order

This is critical for search and organization. The most general keyword comes first, the most specific last.

**Utility class example:** `text-size-large`
- `text` → general: this is about text
- `size` → more specific: we're dealing with font-size
- `large` → most specific: it's the large size

**Custom class example:** `team-list_headshot-wrapper`
- `team-list` → general: the team list section
- `headshot` → more specific: the headshot element
- `wrapper` → most specific: it wraps the headshot

**Why this matters:**
1. **Styles panel search:** Typing `text-` shows all text utilities. Typing `team-list_` shows all team list elements.
2. **Folders:** Classes sort alphabetically within folders, so general-to-specific keeps related classes together.
3. **Readability:** Reads naturally — "text size large" makes sense; "large size text" doesn't.

---

## 12. Keywords & Searchability

Client-First naming enables efficient class searching in the Styles panel.

**Search by prefix:**
- `text-` → all text utility classes
- `margin-` → all margin utilities
- `padding-` → all padding utilities
- `background-` → all background utilities
- `heading-` → all heading utilities
- `container-` → all containers
- `section_` → all section classes (custom)
- `header_` → all header classes (custom)

**Search by element type:**
- `_wrapper` → find all wrappers
- `_image` → find all image classes
- `_grid` → find all grid classes
- `_content` → find all content wrappers

---

## 13. When to Use Utility vs Custom

**Use a UTILITY class when:**
- The style is truly global (used in 10+ places identically)
- It manages a CSS property that should stay unified site-wide
- Changing the value should update every instance (e.g., brand color)
- It's a layout/structure class that's part of the page scaffold

**Use a CUSTOM class when:**
- The element is part of a specific component
- The styling might need to change at specific breakpoints
- The client might request unique changes
- Using utility classes would require 3+ stacked classes
- The element has any unique styling beyond the utility defaults

**In practice:** A typical Client-First project is **majority custom classes** with utility classes for global concerns (spacing, typography scale, colors, structure).

---

## 14. Custom Class Benefits (Webflow-Specific)

### Fast creation
Webflow's Styles panel turns CSS authoring into a visual, click-based workflow. Creating a custom class and styling it visually takes seconds. This is fundamentally different from traditional CSS where hand-writing classes is slow.

### Easier to customize, safer to edit
Editing a custom class affects only that element. There's no risk of accidentally changing styles elsewhere. This is especially important when clients request changes — you can make targeted edits with confidence.

### Responsive updates
Custom classes can be freely adjusted per breakpoint. Need a different layout on mobile? Just switch to the mobile breakpoint and change the custom class's styles. With utility classes, responsive overrides require additional variant classes or complex workarounds.

### Working with clients
Client requests are often "random" — they don't follow a utility system. "Make this bigger", "change this color only here", "swap the order on mobile." Custom classes handle these naturally. Utility classes often can't accommodate one-off requests without new classes anyway.

---

## 15. Working with Clients

Client-First is named "Client-First" for a reason. The naming system is designed to be understandable by non-technical people.

**A client editing in the Editor should:**
- See class names and understand what they relate to
- Navigate the Styles panel and find elements by searching descriptive names
- Make text and content changes in the Editor without needing to understand CSS
- Report issues using class names ("the `team-list_headshot` images are too big")

**Tips for client-friendly projects:**
- Use descriptive section names: `section_how-it-works` not `section_3`
- Name images descriptively: `about_team-photo` not `image-5`
- Keep class names readable as English
- Document custom patterns in a style guide if the project is complex

---

## 16. Responsive Class Updates

When making responsive changes in Webflow:

**Custom classes:** Simply switch breakpoint and update styles. The changes apply only at that breakpoint and below (Webflow's cascading model).

**Utility classes:** More complex. Options:
1. Use responsive visibility utilities: `hide-tablet`, `show-mobile-portrait`
2. Override utility class values at breakpoints (affects all instances — be careful)
3. Create responsive combo variants: `spacer-large is-tablet-small`

**Best practice:** Use custom classes for elements that need unique responsive behavior. Reserve utility class responsive overrides for truly global changes (like reducing section padding on mobile across all sections).

---

## 17. Class Audit Checklist

Use this to audit an existing project or validate a new build:

- [ ] Every custom class has an underscore
- [ ] Every utility class has NO underscore
- [ ] No element has more than 3 stacked classes
- [ ] All names are general-to-specific
- [ ] No abbreviations in any class name
- [ ] Combo classes use the `is-` prefix
- [ ] Folder structure in Styles panel is logical and navigable
- [ ] No orphaned classes (classes with 0 instances)
- [ ] Section classes follow `section_[descriptive-name]` pattern
- [ ] Core structure is present on every page (page-wrapper → main-wrapper → section_ → padding-global → container)

---

## 18. Common Naming Mistakes

| Mistake | Why It's Wrong | Correct |
|---|---|---|
| `bg-blue` | Abbreviated, references specific color value | `background-color-brand` |
| `header-logo` | No underscore — won't create folder | `header_logo` |
| `btn is-lg` | Abbreviated | `button is-large` |
| `large-text-heading` | Specific-to-general order | `heading-style-large` or custom `hero_heading` |
| `div-block-47` | Default Webflow name, meaningless | `about_content-wrapper` |
| `section-3` | No component context | `section_testimonials` |
| `flex-center-gap-20` | CSS value in name | Custom class like `feature_grid` |
| `mt-4 mb-2 px-3` | Tailwind-style shorthand | `margin-top margin-small` or custom class |

---

## 19. Complete Naming Examples Library

### Navigation
```
nav_component
nav_wrapper
nav_logo-link
nav_logo-image
nav_menu
nav_link
nav_link is-active
nav_dropdown-toggle
nav_dropdown-list
nav_dropdown-link
nav_button-wrapper
nav_mobile-trigger
nav_mobile-menu
nav_mobile-overlay
```

### Hero Section
```
hero_component
hero_wrapper
hero_content
hero_heading
hero_description
hero_button-wrapper
hero_image-wrapper
hero_image
hero_background-video
hero_background-overlay
```

### Blog
```
blog-list_component
blog-list_grid
blog-list_item
blog-list_image-wrapper
blog-list_image
blog-list_content
blog-list_category-tag
blog-list_title
blog-list_excerpt
blog-list_meta
blog-list_author-image
blog-list_author-name
blog-list_date
blog-list_read-time

blog-post_header
blog-post_title
blog-post_meta-wrapper
blog-post_author
blog-post_date
blog-post_category
blog-post_featured-image
blog-post_body (Rich Text)
blog-post_sidebar
blog-post_share-wrapper
blog-post_related-heading
```

### Team
```
team-list_component
team-list_grid
team-list_item
team-list_headshot-wrapper
team-list_headshot-image
team-list_headshot-texture-layer
team-list_headshot-background
team-list_name
team-list_role
team-list_bio
team-list_social-wrapper
team-list_social-link
team-list_social-icon
```

### Pricing
```
pricing_component
pricing_grid
pricing_card
pricing_card is-featured
pricing_badge
pricing_plan-name
pricing_price-wrapper
pricing_price
pricing_period
pricing_description
pricing_feature-list
pricing_feature-item
pricing_feature-icon
pricing_feature-text
pricing_button
pricing_footnote
```

### Footer
```
footer_component
footer_wrapper
footer_top-wrapper
footer_logo-link
footer_logo-image
footer_description
footer_links-wrapper
footer_column
footer_column-heading
footer_link
footer_social-wrapper
footer_social-link
footer_social-icon
footer_bottom-wrapper
footer_copyright
footer_legal-link
```

### FAQ
```
faq_component
faq_list
faq_item
faq_question-wrapper
faq_question-text
faq_question-icon
faq_answer-wrapper
faq_answer-text
```

### Forms
```
form_component
form_wrapper
form_block
form_field-wrapper
form_label
form_input
form_textarea
form_select
form_checkbox-wrapper
form_checkbox-input
form_checkbox-label
form_radio-wrapper
form_radio-input
form_radio-label
form_button
form_success-message
form_error-message
```

---

**Source:** https://finsweet.com/client-first/docs/classes-strategy-1 and https://finsweet.com/client-first/docs/classes-strategy-2
