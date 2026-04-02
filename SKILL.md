---
name: webflow-client-first
description: The complete Webflow + Client-First development bible. Every detail of class naming, page structure, spacing, typography, folders, variables, utility systems, CMS collections, dynamic content, custom JavaScript/CSS, Webflow Interactions IX2, GSAP, Finsweet Attributes, Webflow API, Logic automation, Localization, Memberships, Ecommerce, SEO, hosting, publishing, accessibility, components, breakpoints, and the full Webflow Designer. Use this skill whenever the user mentions Webflow, Client-First, Finsweet, Webflow classes, Webflow CMS, Webflow custom code, Webflow embed, Webflow interactions, Webflow API, Webflow responsive, Webflow layout, Webflow Logic, Webflow Localization, Webflow Memberships, Webflow Ecommerce, Webflow SEO, Webflow hosting, Webflow components, Webflow symbols, Webflow Designer, Webflow breakpoints, Webflow grid, Webflow flexbox, Webflow forms, Webflow rich text, Webflow variables, or any question about building, structuring, styling, scripting, publishing, or maintaining a Webflow site. Also trigger when the user asks about class naming conventions, spacing systems, typography systems, page structure patterns, or CSS/HTML architecture in a Webflow context. If the user is working on a Webflow project, mentions .webflow.io, mentions Client-First, mentions Finsweet, or asks about any Webflow feature, trigger this skill.
---

# Webflow + Client-First Complete Development Bible

The definitive reference for building production Webflow sites using the **Finsweet Client-First** framework. This covers every feature, every limitation, every naming convention, every platform constraint — from project setup to deployment.

## Foundational Principle

Every Webflow project begins from the **Client-First cloneable** (https://finsweet.info/client-first-cloneable). Client-First is a complete system — classes, structure, spacing, typography, folders, variables — designed so that any developer or client can understand and maintain the project. The framework's philosophy: **a non-technical person should understand what a class does from its name alone.**

## Reference File Index

This skill is organized into 11 deep reference files. **Read the relevant file(s) before answering any Webflow question.** For questions spanning multiple areas, read multiple files.

| # | File | Covers |
|---|---|---|
| 01 | `references/01-client-first-classes.md` | Class types (utility, custom, global, combo), naming conventions, underscore system, `is-` prefix, deep stacking rules, class creation workflow, global vs instance-specific, when to use utility vs custom, custom class benefits, responsive class updates, client-friendly classes. **Read for ANY naming/class question.** |
| 02 | `references/02-client-first-structure-spacing-typography.md` | Core page structure (page-wrapper → container), every structural class explained, spacing block strategy (spacer- and padding-), spacing wrapper strategy, margin/padding utility classes, section padding, global padding, sizes and rem units, 4pt grid, typography strategy, heading style switching, text utility classes, Rich Text styling, body tag defaults, responsive typography. **Read for ANY layout/structure/spacing/type question.** |
| 03 | `references/03-client-first-systems.md` | Complete utility class inventory (every class in the cloneable), Folders system (custom class folders, utility class folders, nesting, grouping strategies, project-size considerations), Folders strategy (advanced organization), Variables (primitive tokens, semantic tokens, color groups, naming, dark mode prep), Interactions naming convention, Global Styles embed, CSS specificity in Webflow. **Read for ANY organization/variable/interaction-naming question.** |
| 04 | `references/04-client-first-usability.md` | Fluid responsive (clamp(), viewport scaling, implementation), Semantic HTML tags in Webflow (every tag, when to use, how to set), Accessibility (WCAG compliance, ARIA, focus states, screen readers, keyboard nav, skip links, alt text, contrast, form labels), Client-First productivity tips, Webflow productivity tips. **Read for ANY accessibility/responsive/HTML-semantics question.** |
| 05 | `references/05-webflow-designer-platform.md` | The Webflow Designer (every panel: Style, Settings, Navigator, Add, Asset Manager, Pages, CMS, Logic, Components), Elements library (every element type), Breakpoints (all 7, cascading model, base-first), CSS Grid in Webflow, Flexbox in Webflow, Components/Symbols (properties, slots, overrides, limitations), Page types (static, CMS template, utility), Page settings, Project settings, Editor vs Designer, collaboration, autosave, backups, code export, Webflow AI features, Component Canvas, GSAP visual timeline. **Read for ANY Designer/platform feature question.** |
| 06 | `references/06-webflow-cms-complete.md` | CMS architecture, every field type (with detailed notes), Collection Lists (config, limits, nesting), Collection Templates, dynamic binding, conditional visibility (every operator), Reference and Multi-Reference fields (limits, workarounds), Rich Text CMS styling, CMS page settings, Dynamic embeds, CMS in Editor, new CMS features (individual item publishing, draft modes, headless API, CSV imports), Finsweet CMS Attributes (Filter, Sort, Load, Nest, Combine, Select, Prev/Next, Tabs, Slider, Richtext — full attribute reference with every parameter), every CMS platform limit. **Read for ANY CMS question.** |
| 07 | `references/07-custom-code-complete.md` | Where code goes (Head, Footer, Page, Embed — with precedence), JavaScript patterns (DOMContentLoaded, selectors, event delegation, dynamic content), jQuery in Webflow, CSS embeds (scoping, variables, specificity), Webflow Interactions IX2 (every trigger, every action, targeting, limitations), Interaction naming (Client-First convention), GSAP in Webflow (ScrollTrigger, stagger, parallax, horizontal scroll, text split, Lottie, FLIP, SplitType — full recipes), Finsweet Attributes (every non-CMS attribute with parameters), Third-party scripts (loading strategy, common integrations), Custom attributes strategy (data- prefixed, CMS-bound attributes), Performance (script loading order, image optimization, lazy loading, CLS, Core Web Vitals), Debugging (every common gotcha). **Read for ANY code/animation/script question.** |
| 08 | `references/08-webflow-seo-hosting-publishing.md` | SEO in Webflow (meta title/description, Open Graph, Twitter Cards, canonical URLs, auto sitemap, robots.txt, 301 redirects, clean URLs, structured data, heading hierarchy, image alt text, page load speed, Core Web Vitals, auto WebP, responsive images, lazy loading, minification, CDN), Hosting (Fastly/Cloudflare CDN, SSL, HTTP/2, global edge, uptime SLA, DDoS protection), Custom domains (DNS setup, www redirect, multi-domain), Publishing (staging, publishing flow, selective publish), Backups (auto-save, manual backups, restore), Code export (what you get, limitations), Site search (native search), Password protection. **Read for ANY SEO/hosting/publishing question.** |
| 09 | `references/09-webflow-localization-logic-memberships-ecommerce.md` | Localization (setup, primary/secondary locales, locale URLs, CMS field-level localization, hreflang, localized sitemap, RTL support, per-locale element visibility, translation workflow, Localization API, Weglot comparison), Logic automation (triggers, actions, form workflows, CMS automation, email, conditional branching), Memberships (access groups, gated content, user accounts, login/signup, limitations), Ecommerce (products, variants, SKUs, checkout, Stripe, shipping, tax, order management, inventory, limitations), Webflow Analyze (cookieless analytics), Webflow Optimize (A/B testing), Webflow AI features. **Read for ANY localization/automation/membership/ecommerce question.** |
| 10 | `references/10-webflow-api-integrations.md` | Webflow API v2 (every endpoint with method/path, authentication, rate limits, pagination, error handling, bulk operations), Webhooks (every trigger, payload structure, retry logic, setup), Automation platforms (Zapier, Make, n8n, Pipedream — patterns and limitations), Authentication integrations (Memberstack, Outseta, Auth0, Clerk, Supabase), Reverse proxy patterns (Cloudflare Workers, Vercel, Netlify), Analytics (GA4, GTM, Plausible, Fathom), Common integration architectures (blog+email, headless CMS sync, ecommerce+fulfillment, lead capture+CRM, directory sites). **Read for ANY API/integration/webhook question.** |
| 11 | `references/11-component-patterns-recipes.md` | Real-world component patterns with full Client-First class names and nesting: navigation (desktop+mobile, mega menu), hero sections (5 variants), feature grids, pricing tables, testimonials (slider, grid, single), FAQ accordion, blog (listing, detail, sidebar), portfolio/case study, team grid, contact/forms, footer patterns, CTA sections, stats/counters, logo walls, tabbed content, modal/popup, timeline, comparison table, 404 page. Each with responsive considerations and interaction hooks. **Read when building specific components.** |

## Quick Routing

```
Question about...
├── Class names / naming / how to name things → 01
├── Page layout / section structure → 02
├── Spacing / margins / padding approach → 02
├── Typography / fonts / heading sizes → 02
├── Rem / px / sizing → 02
├── Utility classes / what classes exist → 03
├── Folders / organizing styles panel → 03
├── Variables / colors / theming → 03
├── Interaction naming → 03
├── Global Styles embed / specificity → 03
├── Responsive / fluid / clamp() → 04
├── Accessibility / ARIA / semantic HTML → 04
├── Webflow Designer / panels / elements → 05
├── Breakpoints / responsive design in Designer → 05
├── Components / Symbols → 05
├── Grid / Flexbox layout → 05
├── CMS / collections / dynamic content → 06
├── Filtering / sorting / pagination → 06
├── Conditional visibility → 06
├── Finsweet CMS attributes → 06
├── Custom JavaScript → 07
├── Custom CSS → 07
├── Webflow Interactions / IX2 → 07
├── GSAP / animations → 07
├── Finsweet non-CMS attributes → 07
├── Third-party scripts → 07
├── SEO / meta / sitemap → 08
├── Hosting / domains / SSL → 08
├── Publishing / backups / export → 08
├── Localization / multilingual → 09
├── Logic / automation → 09
├── Memberships / auth → 09
├── Ecommerce → 09
├── A/B testing / analytics → 09
├── Webflow API → 10
├── Webhooks → 10
├── Zapier / Make / automation → 10
├── Third-party integrations → 10
├── Building a specific component → 11
└── Multiple areas → read all relevant files
```

## Universal Rules (Apply to Every Response)

### Class Naming
- **Utility classes** = no underscore: `margin-large`, `text-size-medium`
- **Custom classes** = underscore separates folder from element: `header_logo`, `team-list_headshot`
- **Combo classes** = `is-` prefix: `button is-brand`, `section_hero is-dark`
- **Never deep stack** 4+ classes on one element
- **General → specific** word order in names

### Core Structure (Every Page)
```
page-wrapper
  [nav]
  main-wrapper (<main>)
    section_[name] (<section>)
      padding-global + padding-section-[size]
        container-[size]
          [content]
  [footer]
```

### Code Output
- CSS → `<style>` in Embed or Head
- JS → `<script>` in Embed or Footer (preferred)
- Use `data-` attributes for JS targeting, not classes
- Wrap in `DOMContentLoaded` or place before `</body>`
- Webflow loads jQuery by default (can be disabled; IX2 needs it)
- Custom code doesn't render in Designer — must publish to test

### Response Format
1. Ground every answer in Client-First conventions
2. Provide exact class names following the naming system
3. Show HTML/element nesting when relevant
4. Output copy-paste-ready code with placement instructions
5. Call out Webflow-specific constraints
6. Link to Client-First docs when helpful: `https://finsweet.com/client-first/docs/[slug]`
