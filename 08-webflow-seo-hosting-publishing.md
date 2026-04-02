# 08 — SEO, Hosting & Publishing

## 1. SEO in Webflow — Complete Guide

### Page-Level SEO Settings (per page)
- **Title tag:** Set in Page Settings. Max ~60 characters. Include primary keyword.
- **Meta description:** Set in Page Settings. Max ~155 characters. Compelling summary with keyword.
- **Open Graph title/description/image:** For social sharing (Facebook, LinkedIn). Set in Page Settings under Open Graph.
- **Twitter Card:** Optional separate Twitter image/title. Falls back to OG if not set.
- **Canonical URL:** Auto-generated. Override in Page Settings if needed (for duplicate content).
- **Search indexing:** Toggle `noindex` and `nofollow` per page in Page Settings → SEO.

### CMS Template Page SEO
- **Dynamic SEO:** Bind Title tag and Meta description to CMS fields
- **Dynamic OG:** Bind Open Graph image/title to CMS fields
- **Dynamic slug:** Auto-generated from Name field; customizable per item
- **Pattern:** Use CMS field bindings + static text: `[Blog Post Title] | Your Brand`

### Auto Sitemap
- Webflow auto-generates `sitemap.xml` at `yourdomain.com/sitemap.xml`
- Includes all published pages and CMS items
- Updates automatically on publish
- Submit to Google Search Console and Bing Webmaster Tools
- Excludes pages marked as `noindex`
- Localized sitemaps auto-generated when Localization is enabled

### Robots.txt
- Auto-generated at `yourdomain.com/robots.txt`
- Custom robots.txt rules in **Project Settings → SEO → Robots.txt**
- Default allows all crawlers to index everything
- Add disallow rules for staging, admin, or utility pages

### 301 Redirects
- Set in **Project Settings → Hosting → 301 Redirects**
- Old path → New path
- Essential when changing slugs or restructuring URLs
- Preserves SEO equity from old URLs
- Supports wildcard redirects for bulk changes

### Clean URLs
- Webflow generates clean URLs (no trailing slashes, no `.html`)
- CMS items: `/collection-slug/item-slug`
- Static pages: `/page-slug`
- Folder pages: `/folder/page-slug`
- Auto-redirect www → non-www (or vice versa, configurable)

### Heading Hierarchy
- One H1 per page (bound to CMS title on template pages)
- H2 → H3 → H4 hierarchy, never skip levels
- Use heading-style utility classes to decouple visual from semantic
- Screen readers and crawlers use heading hierarchy for content structure

### Image SEO
- Alt text on EVERY image (make it a required CMS field)
- Descriptive file names before upload
- Webflow auto-generates responsive `srcset` for all images
- Webflow auto-serves WebP to supported browsers
- `loading="lazy"` attribute on below-fold images
- Width/height attributes set explicitly to prevent CLS

### Structured Data (Schema)
Webflow doesn't generate structured data automatically. Add via custom code:
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Your Article Title",
  "author": { "@type": "Person", "name": "Author Name" },
  "datePublished": "2024-01-15",
  "image": "https://yourdomain.com/image.jpg"
}
</script>
```
On CMS templates, use Embed elements with CMS-bound values for dynamic schema.

### Core Web Vitals Optimization
- **LCP:** Preload hero image (`<link rel="preload">`), optimize image sizes, minimize render-blocking CSS/JS
- **INP:** Defer non-critical JS, avoid long main-thread tasks
- **CLS:** Set explicit image dimensions, avoid dynamic content insertion above fold, use font-display: swap

---

## 2. Hosting

### Infrastructure
- Webflow hosting on **Fastly CDN** (migrating to **Cloudflare** infrastructure in 2025+)
- Global edge network — content served from nearest PoP
- **SSL/TLS:** Auto-provisioned via Let's Encrypt. HTTPS enforced by default.
- **HTTP/2:** Enabled by default for better multiplexing
- **DDoS protection:** Included
- **Uptime SLA:** 99.99% for Enterprise plans
- **Auto-minification:** CSS and JS automatically minified
- **Gzip/Brotli compression:** Automatic

### Custom Domains
- Configure in **Project Settings → Hosting → Custom Domains**
- **DNS setup:** Add CNAME record pointing to `proxy-ssl.webflow.com` (or A records for apex domain)
- **www redirect:** Configure preferred domain (www or non-www)
- **Multiple domains:** Available on Business+ plans
- **SSL:** Auto-provisioned within minutes of DNS propagation

### Staging vs Production
- **Staging:** `your-project.webflow.io` — always available, publishes instantly
- **Production:** Custom domain(s) — requires DNS setup, publishes separately
- You can publish to staging only (for testing) or to both staging + production

---

## 3. Publishing

### Publishing Flow
1. Make changes in Designer
2. Click **Publish** in top-right
3. Select domains to publish to (staging, production, or both)
4. Webflow builds and deploys
5. CDN cache invalidated globally
6. Changes live within seconds

### Selective Publishing
- Publish to staging for review without affecting production
- Individual CMS item publishing (2025+) — publish one item without full site rebuild

### Backups
- **Auto-save:** Every change saved in real-time
- **Auto-backups:** Webflow creates backups automatically
- **Manual backups:** Create in Project Settings → Backups → "Create Backup"
- **Restore:** Roll back to any backup point (creates a new backup of current state first)
- **No git-style versioning:** No branches, no diffs, no merge. Backups are snapshots.

### Code Export
- Available in Project Settings → Export Code
- Downloads HTML, CSS, JS, assets as a ZIP
- **Included:** Static pages, styles, interactions, assets
- **NOT included:** CMS content (dynamic), form handling, hosting config
- **Use cases:** Migrate away from Webflow, self-host, integrate into other systems

### Password Protection
- Per-page or per-folder password protection
- Set in Page Settings → Access
- Simple password gate (not user authentication)
- For member-based access, use Webflow Memberships or Memberstack

### Site Search
- Webflow provides a native Search element
- Indexes all published content (static + CMS)
- Basic search — no fuzzy matching, no search analytics
- For advanced search, use Algolia or other third-party search integrations
