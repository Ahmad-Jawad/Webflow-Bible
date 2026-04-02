# 06 — Webflow CMS: The Complete Reference

## Table of Contents
1. CMS Architecture
2. Every Field Type (Detailed)
3. Collection Design Principles
4. Collection Lists — Complete Config
5. Collection Templates
6. Dynamic Binding — What Can Be Bound
7. Conditional Visibility — Every Operator
8. Reference Fields
9. Multi-Reference Fields
10. Rich Text CMS Styling
11. CMS in the Editor
12. New CMS Features (2025+)
13. Client-First CMS Naming
14. Finsweet CMS Attributes — Complete Parameter Reference
15. Every Platform Limit
16. CMS Performance Optimization

---

## 1. CMS Architecture

Webflow's CMS is a flat, collection-based content system. No SQL, no relational joins — relationships are via Reference and Multi-Reference fields.

**Hierarchy:** Site → Collections → Items → Fields

**Content flow:** Define Collection → Add Fields → Create Items → Place Collection Lists on pages → Bind fields to elements → Publish

---

## 2. Every Field Type

### Plain Text
- **Use:** Short text (names, titles, one-line descriptions)
- **Max length:** 256 characters
- **Binding:** Text elements, link text, alt text, meta tags
- **Notes:** No formatting. Single line. Use for anything short.

### Rich Text
- **Use:** Long-form content (blog bodies, descriptions)
- **Supports:** Headings (H2-H6), paragraphs, bold, italic, links, lists (ordered/unordered), images, embedded videos, blockquotes, code blocks, horizontal rules
- **Binding:** Rich Text element only
- **Notes:** Cannot bind to plain text elements. Style globally via Rich Text nested selectors. Images inside Rich Text have limited styling control. Cannot embed custom HTML inside Rich Text via the Editor (only via API).

### Image
- **Use:** Single image (thumbnails, hero images, author photos)
- **Returns:** Image URL with auto-generated responsive srcset
- **Binding:** Image elements (src), background images
- **Notes:** Supports alt text field per image. Auto WebP conversion. Max file size: 4MB.

### Multi-Image
- **Use:** Image galleries, multiple project screenshots
- **Returns:** Array of images
- **Binding:** Lightbox gallery, slider (with workarounds)
- **Notes:** No individual metadata per image (no per-image alt text or caption). Limited to lightbox gallery display natively. For more control, use a separate "Gallery Images" collection with Reference fields.

### Video
- **Use:** YouTube/Vimeo URLs
- **Binding:** Video embed element
- **Notes:** Paste URL, Webflow auto-generates embed. No self-hosted video support in this field type.

### Link
- **Use:** External URLs
- **Binding:** Link elements, buttons
- **Notes:** Full URL including https://. Can open in new tab.

### Email
- **Use:** Email addresses
- **Binding:** Link elements (auto-creates mailto:)
- **Notes:** Validated email format.

### Phone
- **Use:** Phone numbers
- **Binding:** Link elements (auto-creates tel:)
- **Notes:** Stored as string, not validated.

### Number
- **Use:** Prices, quantities, counts, ratings, sort order
- **Binding:** Text elements, custom attributes
- **Notes:** Integer or decimal. Useful for manual sort order (create "Order" field, sort Collection List by it). Can do basic formatting (commas, decimals) via Webflow's formatting options.

### Date/Time
- **Use:** Publish dates, event dates, deadlines
- **Binding:** Text elements (with date formatting options)
- **Notes:** ISO format. Webflow provides display format options (long, short, relative). Useful for filtering (before/after date conditions) and sorting.

### Switch (Boolean)
- **Use:** Toggles — featured, published, active, show/hide
- **Binding:** Conditional visibility conditions
- **Notes:** true/false. The most powerful field for conditional logic. Use "Featured" switch to control homepage display. Use "Published" switch for draft control.

### Color
- **Use:** Accent colors, theme colors per item
- **Binding:** Background color, text color, border color
- **Notes:** Returns hex value. Can bind to style properties. Useful for CMS-driven theming (each category has its own color).

### Option (Dropdown)
- **Use:** Status, category type, predefined choices
- **Binding:** Text elements, conditional visibility
- **Notes:** Predefined list of options. Cannot be dynamically populated. Good for statuses (Draft, In Review, Published) or types (Blog Post, Tutorial, Case Study).

### File
- **Use:** Downloadable files (PDFs, documents, spreadsheets)
- **Binding:** Link elements (downloads the file)
- **Notes:** Max file size varies by plan. Stored on Webflow CDN.

### Reference (Single)
- **Use:** One-to-one or many-to-one relationships. Blog Post → Author. Product → Category.
- **Binding:** Access referenced item's fields via nested binding. Display author name, photo, bio from referenced Author item.
- **Limits:** One referenced item per field. Create multiple reference fields for multiple relationships (e.g., Primary Category + Secondary Category as separate fields).

### Multi-Reference
- **Use:** Many-to-many relationships. Blog Post → multiple Categories. Product → multiple Features.
- **Binding:** Nested Collection List inside the parent Collection List item
- **Limits:** Max 5 Multi-Reference Collection Lists per page. Max ~10 items displayed per Multi-Reference. Cannot filter or sort nested Multi-Reference items independently.

---

## 3. Collection Design Principles

- Name collections as plural nouns: "Blog Posts", "Team Members", "Categories"
- Add a "Featured" switch for homepage/highlight control
- Add an "Order" number for manual sort control
- Add a "Thumbnail" image for list views even if the main image is different
- Keep the slug field clean — it becomes the URL path
- Plan Reference relationships BEFORE building — restructuring is painful
- Consider future filtering needs when choosing field types
- Use Option fields for fixed categories; use Reference fields for categories that might grow
- Rich Text fields are powerful but harder to style — constrain their use to actual long-form content

---

## 4. Collection Lists — Complete Config

### Settings on a Collection List:
- **Source:** Which collection to pull from
- **Filter:** Conditions to include/exclude items (see section 7)
- **Sort:** Order by field (ascending or descending). Multiple sort fields supported.
- **Limit:** How many items to show (1-100)
- **Offset:** Skip N items from the start (useful for "Show 3, skip the first 1 that's already displayed elsewhere")
- **Pagination:** Enable/disable native pagination element

### Collection List Nesting:
```
Collection List Wrapper
  Collection List
    Collection Item (repeats per CMS entry)
      [your elements, bound to CMS fields]
  Pagination (optional)
  Empty State (optional — shown when no items match filters)
```

---

## 5. Collection Templates

Auto-generated detail page for each item in a collection.

**URL structure:** `/collection-slug/item-slug` (e.g., `/blog/my-first-post`)

**What's available:** All fields from the current item, plus fields from referenced items. Can also place additional Collection Lists for related content.

**Client-First template structure:**
```
page-wrapper
  [nav]
  main-wrapper
    section_[collection]-header
      padding-global + padding-section-large
        container-[size]
          [dynamic title, meta, etc.]
    section_[collection]-content
      padding-global + padding-section-medium
        container-small
          [Rich Text bound to body field]
    section_related
      padding-global + padding-section-medium
        container-large
          [Collection List of related items]
  [footer]
```

---

## 6. Dynamic Binding

### What Can Be Bound to CMS Fields:
- **Text content** (headings, paragraphs, text blocks, links)
- **Image source** (img src)
- **Image alt text**
- **Background image** (on any element)
- **Link URL** (href)
- **Video URL**
- **Color properties** (background-color, text color, border color)
- **Custom attributes** (data-* values can be CMS-bound)
- **Visibility conditions** (show/hide based on field values)
- **Open Graph / meta** (on template pages)

### What CANNOT Be Bound:
- CSS class names
- CSS Grid/Flexbox properties
- Font family
- CSS animations/transitions
- Element structure (cannot conditionally add/remove elements beyond visibility)
- Interaction triggers
- Custom code (not directly — but you can embed CMS values into Embed elements)

---

## 7. Conditional Visibility — Every Operator

Conditions available on elements inside Collection Lists and Template pages:

### For Text Fields:
- Is set / Is not set
- Equals / Does not equal
- Contains / Does not contain

### For Number Fields:
- Is set / Is not set
- Equals / Does not equal / Greater than / Less than

### For Date Fields:
- Is set / Is not set
- Is before / Is after / Is on
- Is in the past / Is in the future (dynamic)

### For Switch (Boolean):
- Is ON / Is OFF

### For Reference:
- Is set / Is not set
- Equals [specific item]

### For Option:
- Is set / Is not set
- Equals / Does not equal [specific option]

### For Image/File:
- Is set / Is not set

**Logic:** All conditions on a single element are AND (all must be true). No OR logic natively. For OR logic, use two separate elements with different conditions, or Finsweet CMS Filter.

---

## 8-9. Reference & Multi-Reference

### Reference Field Patterns
```
Blog Post → Author (Reference to Team Members)
Blog Post → Category (Reference to Categories)
Product → Brand (Reference to Brands)
Event → Venue (Reference to Venues)
```

Access referenced item fields via nested binding. Click "Get text from Blog Posts" → "Author" → "Name" in the binding dropdown.

### Multi-Reference Patterns
```
Blog Post → Categories (Multi-Reference to Categories)
Product → Features (Multi-Reference to Features)
Course → Instructors (Multi-Reference to Team Members)
```

Display via nested Collection List inside parent list item, bound to the Multi-Reference field.

### Multi-Reference Limits
- Max 5 nested Multi-Reference lists per page
- Max ~10 items displayed per nested list
- Cannot filter/sort nested items
- Cannot nest a regular Collection List inside another Collection List — ONLY via Multi-Reference
- Workaround: Finsweet CMS Nest breaks these limitations

---

## 10. Rich Text CMS Styling

Style Rich Text nested elements globally:
1. Place a Rich Text element on the page (or in a template)
2. Click into the Rich Text element in Designer
3. Click on a nested element (e.g., an H2 inside the Rich Text)
4. Webflow creates a "All H2s" selector scoped to the Rich Text class
5. Style it — these styles apply to ALL Rich Text blocks with that class project-wide

**Nested elements you can style:**
H1, H2, H3, H4, H5, H6, Paragraph, Link, Bold, Italic, Ordered List, Unordered List, List Item, Blockquote, Figure, Figure Caption, Image

**Add spacing, colors, sizes, etc. — it cascades globally to all Rich Text content.**

---

## 11-12. CMS in Editor & New Features

### Editor CMS Capabilities
- Add, edit, delete CMS items
- Edit text, images, files, dates, switches, options, references
- Publish/unpublish individual items
- Cannot modify collection structure or field definitions

### New CMS Features (2025+)
- **Individual CMS item publishing:** Publish/unpublish a single item without full site republish
- **Draft modes:** Edit published items without affecting the live version until you publish
- **Headless CMS:** Content Delivery APIs for delivering content to external apps/sites
- **Expanded item limits:** Business plans support up to 20,000 CMS items
- **Improved API:** Stronger REST API for programmatic CMS management
- **CSV imports:** Target specific locales when importing, bulk update translations
- **Per-page CSS optimization:** CSS only loads for elements used on that page

---

## 13. Client-First CMS Naming

Follow standard Client-First naming with CMS-specific prefixes:
```
blog-list_component, blog-list_grid, blog-list_item, blog-list_image, blog-list_title
blog-post_header, blog-post_body, blog-post_sidebar
team-list_grid, team-list_item, team-list_headshot
portfolio-list_grid, portfolio-list_card, portfolio-list_thumbnail
faq-list_item, faq-list_question, faq-list_answer
event-list_card, event-list_date, event-list_title
```

---

## 14. Finsweet CMS Attributes — Complete Reference

### CMS Filter (`fs-cmsfilter`)
```
fs-cmsfilter-element="list"         → on Collection List wrapper
fs-cmsfilter-element="empty"        → on empty state element
fs-cmsfilter-element="results-count" → shows "X results" text
fs-cmsfilter-element="clear"        → clear all filters button
fs-cmsfilter-element="reset"        → reset to initial state
fs-cmsfilter-field="[field-name]"   → binds filter control to CMS field
fs-cmsfilter-type="checkbox"        → filter type (checkbox, radio, range, select, text)
fs-cmsfilter-active="true"          → class applied when filter is active
fs-cmsfilter-debounce="200"         → milliseconds delay before filtering (text input)
fs-cmsfilter-animation="fade"       → transition animation (fade, slide, none)
fs-cmsfilter-filtersreset="true"    → clear active filters when other filters change
fs-cmsfilter-rangeslider="true"     → enable range slider for number fields
```

### CMS Sort (`fs-cmssort`)
```
fs-cmssort-element="trigger"        → on sort button
fs-cmssort-field="[field-name]"     → CMS field to sort by
fs-cmssort-order="asc"              → initial sort direction (asc/desc)
fs-cmssort-type="number"            → value type (text, number, date)
```

### CMS Load (`fs-cmsload`)
```
fs-cmsload-element="list"           → on Collection List wrapper
fs-cmsload-element="loader"         → on load-more button
fs-cmsload-element="loading"        → loading indicator element
fs-cmsload-mode="load"              → mode: "load" (button) or "infinite" (scroll)
fs-cmsload-resetix="true"           → re-run Webflow interactions on new items
fs-cmsload-animation="fade"         → animation for new items
fs-cmsload-duration="300"           → animation duration in ms
```

### CMS Nest (`fs-cmsnest`)
```
fs-cmsnest-element="list"           → on the inner/target Collection List
fs-cmsnest-collection="[slug]"      → collection slug to fetch items from
fs-cmsnest-field="[field-name]"     → field to match between collections
```

### CMS Combine (`fs-cmscombine`)
```
fs-cmscombine-element="list"        → on each Collection List to merge
fs-cmscombine-target="[id]"        → ID of the target list that receives combined items
```

### CMS Prev/Next (`fs-cmsprevnext`)
```
fs-cmsprevnext-element="previous"   → on previous link
fs-cmsprevnext-element="next"       → on next link
fs-cmsprevnext-collection="[slug]"  → collection slug
fs-cmsprevnext-sort="[field]"       → sort field for ordering
```

**Loading all CMS attributes:**
```html
<script defer src="https://cdn.jsdelivr.net/npm/@finsweet/attributes@1/attributes.js"></script>
```

---

## 15. Every Platform Limit

| Resource | Limit | Plan Notes |
|---|---|---|
| Collections per project | 20 (CMS), 40 (Business), 100 (Enterprise) | |
| Items per collection | 2,000 (CMS), 10,000 (Business), 20,000 (Enterprise) | |
| Fields per collection | 60 max | |
| Collection Lists per page | No hard limit, but performance degrades >20 | |
| Items per Collection List | 100 max displayed | Use fs-cmsload for more |
| Nested Collection Lists | Only via Multi-Reference | Max 5 per page |
| Multi-Reference display | ~10 items max | Use fs-cmsnest for more |
| Static pages per project | 150 (CMS), 300 (Business) | |
| Form submissions | 500/month (CMS), 2,500/month (Business) | |
| File upload size | 10MB per file | |
| Image size | 4MB per image | |
| Custom code per embed | No hard limit, but keep reasonable | |
| Backups | Last 20+ backups (auto) | |
| Custom domains | 1 (basic), 3+ (business+) | |
| API rate limit | 60 req/min (CMS), 120 req/min (Business) | |

---

## 16. CMS Performance

- Limit Collection List items to what's actually needed
- Use image compression; Webflow auto-generates responsive images
- Avoid loading multiple heavy Collection Lists on one page
- Use conditional visibility to hide empty elements (reduces rendered DOM)
- Use `loading="lazy"` on below-fold images
- Paginate or use fs-cmsload for long lists instead of showing 100 items
- For frequently updated content, use individual item publishing to avoid full republishes
