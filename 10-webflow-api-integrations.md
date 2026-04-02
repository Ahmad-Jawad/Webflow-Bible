# 10 — Webflow API & Integrations: The Complete Reference

## Table of Contents
1. API Overview & Authentication
2. API v2 vs v1
3. Rate Limits & Pagination
4. Error Handling
5. Sites API — Every Endpoint
6. Collections API — Every Endpoint
7. CMS Items API — Every Endpoint
8. CMS Items — Create, Update, Delete Patterns
9. Publishing API
10. Forms API
11. Ecommerce API
12. Users (Memberships) API
13. Components API
14. Pages API
15. Webhooks — Every Trigger & Payload
16. Webhook Setup & Best Practices
17. Automation Platforms — Zapier
18. Automation Platforms — Make (Integromat)
19. Automation Platforms — n8n
20. Automation Platforms — Pipedream
21. Authentication Integrations (Memberstack, Outseta, Auth0, Clerk, Supabase)
22. Reverse Proxy Patterns
23. Analytics Integrations
24. Email Marketing Integrations
25. Common Integration Architectures
26. Headless CMS Delivery API (2025+)

---

## 1. API Overview & Authentication

### Base URL
```
https://api.webflow.com/v2
```

### Authentication Methods

**Bearer Token (Site API Token):**
1. Project Settings → Integrations → API Access
2. Generate a token
3. Scope to minimum permissions needed
4. Include in every request:
```
Authorization: Bearer YOUR_API_TOKEN
Content-Type: application/json
```

**OAuth 2.0 (for apps/integrations):**
- Register app at developers.webflow.com
- OAuth flow: authorize → callback → access token
- Use for multi-site or multi-user integrations
- Tokens can be scoped per site

### Request Format
- All requests use JSON bodies
- All responses return JSON
- Use `Content-Type: application/json` for POST/PATCH/PUT

---

## 2. API v2 vs v1

| Feature | v1 (Deprecated) | v2 (Current) |
|---|---|---|
| Base URL | `/v1/` | `/v2/` |
| Pagination | Offset-based | Cursor-based |
| Error messages | Basic | Detailed with error codes |
| Endpoints | Legacy structure | RESTful, consistent |
| Documentation | Legacy docs | developers.webflow.com |
| Status | Deprecated — do not use | Active — use for all new work |

**Always use v2.** v1 may be removed without notice.

---

## 3. Rate Limits & Pagination

### Rate Limits
| Plan | Limit |
|---|---|
| CMS Site | 60 requests/minute |
| Business Site | 120 requests/minute |
| Enterprise | Custom (typically 300+) |

**When rate limited:** API returns `429 Too Many Requests`. Implement exponential backoff:
```javascript
async function fetchWithRetry(url, options, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    const response = await fetch(url, options);
    if (response.status === 429) {
      const retryAfter = response.headers.get('Retry-After') || Math.pow(2, i);
      await new Promise(resolve => setTimeout(resolve, retryAfter * 1000));
      continue;
    }
    return response;
  }
  throw new Error('Max retries exceeded');
}
```

### Pagination (Cursor-Based)
```javascript
// First request
GET /v2/collections/{id}/items?limit=100

// Response includes:
{
  "items": [...],
  "pagination": {
    "limit": 100,
    "offset": 0,
    "total": 350
  }
}

// Next page:
GET /v2/collections/{id}/items?limit=100&offset=100
```

For v2 cursor-based pagination, use the `offset` parameter to page through results.

---

## 4. Error Handling

### Common Error Codes
| Code | Meaning | Action |
|---|---|---|
| 400 | Bad Request — malformed body or missing required fields | Check request body |
| 401 | Unauthorized — invalid or missing token | Check API token |
| 403 | Forbidden — token lacks permission | Check token scopes |
| 404 | Not Found — resource doesn't exist | Check IDs and paths |
| 409 | Conflict — duplicate slug or constraint violation | Change slug or resolve conflict |
| 422 | Unprocessable Entity — validation failed | Check field values match schema |
| 429 | Rate Limited | Implement backoff/retry |
| 500 | Server Error — Webflow issue | Retry after delay |

### Error Response Format
```json
{
  "code": 422,
  "message": "Validation failed",
  "externalReference": "error-id-123",
  "details": [
    { "field": "name", "message": "Name is required" }
  ]
}
```

---

## 5. Sites API

```
GET    /v2/sites                          → List all sites in workspace
GET    /v2/sites/{site_id}                → Get site details
POST   /v2/sites/{site_id}/publish        → Publish site
GET    /v2/sites/{site_id}/domains        → List custom domains
```

### Publish Site
```http
POST /v2/sites/{site_id}/publish
Content-Type: application/json

{
  "domains": ["yourdomain.com", "www.yourdomain.com"]
}
```
Omit `domains` to publish to all configured domains.

---

## 6. Collections API

```
GET    /v2/sites/{site_id}/collections              → List all collections
GET    /v2/collections/{collection_id}               → Get collection details + schema
```

### Collection Detail Response
```json
{
  "id": "collection-id",
  "displayName": "Blog Posts",
  "singularName": "Blog Post",
  "slug": "blog-posts",
  "fields": [
    {
      "id": "field-id",
      "type": "PlainText",
      "slug": "name",
      "displayName": "Name",
      "isRequired": true,
      "isEditable": true
    },
    {
      "id": "field-id-2",
      "type": "RichText",
      "slug": "post-body",
      "displayName": "Post Body",
      "isRequired": false
    }
  ]
}
```

**Field slugs** are what you use in the Items API to reference fields. They're the lowercase, dash-separated version of the field name.

---

## 7-8. CMS Items API

### List Items
```http
GET /v2/collections/{collection_id}/items
```
Query params: `limit` (1-100, default 100), `offset`, `cmsLocaleId` (for localized content)

### Get Single Item
```http
GET /v2/collections/{collection_id}/items/{item_id}
```

### Create Item
```http
POST /v2/collections/{collection_id}/items
Content-Type: application/json

{
  "isArchived": false,
  "isDraft": false,
  "fieldData": {
    "name": "My New Blog Post",
    "slug": "my-new-blog-post",
    "post-body": "<h2>Introduction</h2><p>This is rich text HTML.</p>",
    "author": "REFERENCED_ITEM_ID",
    "categories": ["CATEGORY_ID_1", "CATEGORY_ID_2"],
    "featured": true,
    "publish-date": "2024-01-15T00:00:00.000Z",
    "thumbnail": {
      "url": "https://example.com/image.jpg",
      "alt": "Blog post thumbnail"
    },
    "order": 5
  }
}
```

**Field type → API value mapping:**
| Field Type | API Value Format |
|---|---|
| Plain Text | `"string value"` |
| Rich Text | `"<p>HTML string</p>"` |
| Image | `{ "url": "https://...", "alt": "description" }` |
| Number | `123` or `45.67` |
| Date/Time | `"2024-01-15T00:00:00.000Z"` (ISO 8601) |
| Switch | `true` or `false` |
| Color | `"#FF5733"` |
| Option | `"option-slug"` |
| Link | `"https://example.com"` |
| Email | `"user@example.com"` |
| Phone | `"+1234567890"` |
| File | `{ "url": "https://..." }` |
| Reference | `"referenced_item_id"` (string) |
| Multi-Reference | `["item_id_1", "item_id_2"]` (array of strings) |

**Important:**
- New items are **Draft** by default unless `"isDraft": false`
- Draft items are NOT visible on the published site
- You must publish items separately (see Publishing below)
- Slug must be unique within the collection
- Name field is always required

### Update Item
```http
PATCH /v2/collections/{collection_id}/items/{item_id}
Content-Type: application/json

{
  "fieldData": {
    "name": "Updated Title",
    "featured": false
  }
}
```
**Only include fields you want to change.** Omitted fields remain unchanged.

### Delete Item
```http
DELETE /v2/collections/{collection_id}/items/{item_id}
```
Permanent deletion. Cannot be undone via API.

### Publish Items
```http
POST /v2/collections/{collection_id}/items/publish
Content-Type: application/json

{
  "itemIds": ["item_id_1", "item_id_2", "item_id_3"]
}
```
Publishes specific items. The site may also need a full publish for changes to appear if the page structure references the items.

### Bulk Operations Pattern
```javascript
// Create 50 items with rate limit awareness
const items = [...]; // array of 50 items
const BATCH_SIZE = 10;
const DELAY_MS = 1000;

for (let i = 0; i < items.length; i += BATCH_SIZE) {
  const batch = items.slice(i, i + BATCH_SIZE);
  const promises = batch.map(item =>
    fetch(`https://api.webflow.com/v2/collections/${collectionId}/items`, {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${token}`, 'Content-Type': 'application/json' },
      body: JSON.stringify({ fieldData: item })
    })
  );
  await Promise.all(promises);
  await new Promise(resolve => setTimeout(resolve, DELAY_MS));
}

// Then publish all at once
await fetch(`https://api.webflow.com/v2/collections/${collectionId}/items/publish`, {
  method: 'POST',
  headers: { 'Authorization': `Bearer ${token}`, 'Content-Type': 'application/json' },
  body: JSON.stringify({ itemIds: createdItemIds })
});
```

---

## 9. Publishing API

```http
POST /v2/sites/{site_id}/publish
Content-Type: application/json

{
  "domains": ["yourdomain.com"]
}
```
Triggers a full site publish. Use after bulk CMS changes or structural updates. Takes a few seconds to a few minutes depending on site size.

---

## 10. Forms API

```
GET /v2/sites/{site_id}/forms                              → List all forms
GET /v2/sites/{site_id}/forms/{form_id}/submissions         → List submissions
GET /v2/sites/{site_id}/forms/{form_id}/submissions/{sub_id} → Get single submission
DELETE /v2/sites/{site_id}/forms/{form_id}/submissions/{sub_id} → Delete submission
```

### Alternative: Custom Form Action
Instead of Webflow's form handler, redirect forms to external endpoints:
1. Select Form element in Designer
2. Settings panel → Action: enter external URL
3. Form POSTs to that URL instead of Webflow

Common external handlers: Zapier Webhooks, Make Webhooks, Formspree, Basin, Getform, custom API endpoints.

---

## 11. Ecommerce API

```
GET    /v2/sites/{site_id}/products                    → List products
GET    /v2/sites/{site_id}/products/{product_id}        → Get product
POST   /v2/sites/{site_id}/products                    → Create product
PATCH  /v2/sites/{site_id}/products/{product_id}        → Update product
GET    /v2/sites/{site_id}/orders                       → List orders
GET    /v2/sites/{site_id}/orders/{order_id}             → Get order
PATCH  /v2/sites/{site_id}/orders/{order_id}/fulfill     → Fulfill order
PATCH  /v2/sites/{site_id}/orders/{order_id}/unfulfill   → Unfulfill order
PATCH  /v2/sites/{site_id}/orders/{order_id}/refund      → Refund order
GET    /v2/sites/{site_id}/inventory/{item_id}           → Get inventory
PATCH  /v2/sites/{site_id}/inventory/{item_id}           → Update inventory
```

---

## 12. Users (Memberships) API

```
GET    /v2/sites/{site_id}/users                → List users
GET    /v2/sites/{site_id}/users/{user_id}       → Get user
POST   /v2/sites/{site_id}/users/invite          → Invite user
PATCH  /v2/sites/{site_id}/users/{user_id}       → Update user
DELETE /v2/sites/{site_id}/users/{user_id}       → Delete user
GET    /v2/sites/{site_id}/accessgroups          → List access groups
```

---

## 13-14. Components & Pages API

```
GET    /v2/sites/{site_id}/components               → List components
GET    /v2/sites/{site_id}/components/{component_id} → Get component details

GET    /v2/sites/{site_id}/pages                → List pages
GET    /v2/sites/{site_id}/pages/{page_id}       → Get page details
PATCH  /v2/sites/{site_id}/pages/{page_id}       → Update page (SEO settings)
```

Pages API allows updating: title, slug, meta description, OG settings, noindex/nofollow — useful for programmatic SEO management.

---

## 15-16. Webhooks

### Every Webhook Trigger

| Trigger | Event |
|---|---|
| `form_submission` | Form submitted on the site |
| `site_publish` | Site published to any domain |
| `collection_item_created` | New CMS item created |
| `collection_item_changed` | Existing CMS item updated |
| `collection_item_deleted` | CMS item deleted |
| `collection_item_unpublished` | CMS item unpublished |
| `ecommerce_new_order` | New ecommerce order placed |
| `ecommerce_order_changed` | Order status updated |
| `ecommerce_inventory_changed` | Inventory quantity changed |
| `memberships_user_account_added` | New user signed up |
| `memberships_user_account_updated` | User profile updated |

### Payload Structure
```json
{
  "_id": "webhook-event-id",
  "triggerType": "form_submission",
  "createdOn": "2024-01-15T12:00:00.000Z",
  "site": { "_id": "site-id", "shortName": "my-site" },
  "payload": {
    "formId": "form-abc123",
    "formName": "Contact Form",
    "submittedAt": "2024-01-15T12:00:00.000Z",
    "data": {
      "Name": "Jane Doe",
      "Email": "jane@example.com",
      "Message": "Hello, I'm interested in your services."
    }
  }
}
```

### Setup
1. **Project Settings → Integrations → Webhooks**
2. Add webhook URL (your endpoint)
3. Select trigger type(s)
4. Webflow sends POST request on each trigger

### Best Practices
- Respond with `200 OK` within 30 seconds (Webflow retries on timeout/failure)
- Webflow retries failed webhooks with exponential backoff
- Log all incoming webhooks for debugging
- Validate source — Webflow doesn't natively sign webhooks (use a secret URL path segment)
- Process webhooks asynchronously — accept immediately, process in background
- Idempotency: handle duplicate deliveries gracefully (check for duplicate event IDs)

---

## 17-20. Automation Platforms

### Zapier
**Webflow trigger events in Zapier:**
- New Form Submission → triggers Zap
- New CMS Item → triggers Zap
- New/Updated Ecommerce Order → triggers Zap

**Webflow actions in Zapier:**
- Create CMS Item
- Update CMS Item
- Get CMS Item
- Publish Site

**Common Zaps:**
- Form submission → Create HubSpot contact → Send Slack notification
- New blog post → Post to social media (Buffer, Twitter, LinkedIn)
- New order → Create shipping label (ShipStation) → Send tracking email
- Form submission → Add row to Google Sheet → Send email via Gmail

### Make (Integromat)
More powerful than Zapier for complex workflows:
- **Modules:** HTTP, JSON, Iterator, Aggregator, Router, Data Store, Text Parser
- **Webflow module:** Full CRUD on CMS items, forms, ecommerce
- **Branching:** Route data based on conditions (IF/ELSE paths)
- **Iterators:** Process arrays (e.g., loop through multi-reference items)
- **Data stores:** Persist data between executions (simple database)
- **Scheduling:** Cron-style scheduling for batch operations
- **Error handling:** Per-module error handling with retry/fallback

**Best for:** Bulk CMS operations, complex data transformations, multi-step workflows, data synchronization between Webflow and other systems.

### n8n (Self-Hosted)
- Open-source alternative to Zapier/Make
- **Self-hosted:** Docker, cloud VM, or n8n Cloud
- No per-operation costs (unlimited executions when self-hosted)
- Has Webflow node with full API access
- Good for high-volume automations
- Supports custom JavaScript code nodes for complex logic
- Community nodes extend functionality

### Pipedream
- Developer-friendly webhook receiver and workflow platform
- Write Node.js/Python code steps alongside pre-built integrations
- Generous free tier
- Real-time execution with instant webhook response
- Built-in data stores, key-value storage
- Good for: webhook processing, API orchestration, data transformation

---

## 21. Authentication Integrations

### Memberstack
- Deep Webflow integration via script + custom attributes
- Custom login/signup forms styled in Webflow Designer
- Element gating: `data-ms-content="members"`, `data-ms-content="!members"`, `data-ms-content="plan:premium"`
- Stripe payment integration for paid plans
- Custom fields on user profiles
- JSON web tokens for API auth
- Webhooks for user events
- Full REST API
- Docs: https://docs.memberstack.com

### Outseta
- All-in-one: CRM + billing + auth + support
- Embeddable widgets or custom forms
- Stripe integration
- Content gating via script
- Less Webflow-specific than Memberstack but more features beyond auth

### Auth0
- Enterprise-grade authentication
- Social login (Google, Facebook, GitHub, etc.)
- Multi-factor authentication
- Requires custom JavaScript integration
- Redirect-based auth flow
- JWT token validation on client side
- Complex setup — requires developer

### Clerk
- Modern auth with great DX
- Pre-built UI components (embeddable)
- Social login, MFA, magic links
- Requires custom integration with Webflow
- Better for app-like experiences than marketing sites

### Supabase Auth
- Open-source Firebase alternative
- Email/password, social, magic link, phone auth
- Row-level security for data access
- Requires custom JavaScript
- Best when combined with Supabase database for dynamic data

---

## 22. Reverse Proxy Patterns

### Why Proxy
- Serve Webflow at `/blog` while your app is at `/app` on the same domain
- Add server-side logic (redirects, auth, A/B testing, edge functions)
- Combine Webflow marketing pages with a web application
- Custom headers, security policies, caching rules

### Cloudflare Workers
```javascript
export default {
  async fetch(request) {
    const url = new URL(request.url);
    if (url.pathname.startsWith('/blog') || url.pathname === '/') {
      const webflowUrl = `https://your-project.webflow.io${url.pathname}`;
      const response = await fetch(webflowUrl, {
        headers: { 'Host': 'your-project.webflow.io' }
      });
      return new Response(response.body, {
        status: response.status,
        headers: response.headers
      });
    }
    return fetch(`https://your-app.com${url.pathname}`, request);
  }
};
```

### Vercel Rewrites (vercel.json)
```json
{
  "rewrites": [
    { "source": "/blog/:path*", "destination": "https://your-project.webflow.io/blog/:path*" },
    { "source": "/:path*", "destination": "https://your-app.vercel.app/:path*" }
  ]
}
```

### Netlify Redirects (_redirects file)
```
/blog/*  https://your-project.webflow.io/blog/:splat  200
/*       /index.html  200
```

### Important Proxy Considerations
- Update Webflow's canonical URLs to your real domain
- Update sitemap references to use the real domain
- Handle CSS/JS asset paths (they may reference webflow.io)
- SSL termination at the proxy layer
- Cache headers — respect Webflow's cache and add your own
- Monitor for Webflow publishing changes that might break paths

---

## 23. Analytics Integrations

### Google Analytics 4 (GA4)
```html
<!-- Project Settings → Head -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXX');
</script>
```

### Google Tag Manager (GTM)
Add Head and Body snippets per GTM instructions. Use GTM for managing all tracking (GA4, Facebook Pixel, LinkedIn, etc.) from one interface.

### Privacy-Focused Alternatives
- **Plausible** (plausible.io) — lightweight, cookieless, GDPR-compliant
- **Fathom** (usefathom.com) — similar to Plausible, privacy-first
- **Webflow Analyze** — built-in, cookieless (see reference 09)

---

## 24. Email Marketing Integrations

### Native Webflow Form → Email Platform
Use webhooks or Zapier/Make to connect Webflow forms to:
- **Mailchimp** — Add subscriber to list/audience
- **ConvertKit (Kit)** — Add subscriber with tags
- **Klaviyo** — Add profile with custom properties (best for ecommerce)
- **Sendinblue (Brevo)** — Add contact to list
- **ActiveCampaign** — Create contact with automation trigger

### Embedded Forms
Many email platforms provide embeddable HTML forms. Paste into a Webflow Embed element. Style with custom CSS to match your design.

---

## 25. Common Integration Architectures

### Blog + Email Newsletter
```
Webflow CMS (Blog Posts)
  → New item webhook
  → Make/Zapier
  → Email platform (send new post notification)
  
Webflow Form (Newsletter signup)
  → Webhook / Zapier
  → Email platform (add subscriber)
```

### Headless CMS Sync (External CMS → Webflow)
```
External CMS (Contentful, Sanity, Airtable)
  → Webhook on content change
  → Make/n8n workflow
  → Webflow CMS API: create/update items
  → Webflow Publish API: trigger rebuild
```

### Ecommerce + Fulfillment
```
Webflow Ecommerce order
  → Webhook (ecommerce_new_order)
  → Make workflow
  → ShipStation/Shippo: create shipping label
  → Webflow API: update order status to fulfilled
  → Email: send tracking info to customer
```

### Lead Capture + CRM
```
Webflow Form
  → Webhook / Zapier
  → CRM (HubSpot/Salesforce/Pipedrive): create contact
  → Slack: notify sales team
  → Email sequence: add to nurture campaign
```

### Directory / Marketplace Site
```
Webflow CMS (Listings collection)
  + Finsweet CMS Filter (user-facing search/filter)
  + Finsweet CMS Sort (user-facing sorting)
  + Finsweet CMS Load (pagination / load more)
  + Memberstack (gated content / user submissions)
  + Custom JS (interactive features)
  = App-like experience without a traditional backend
```

---

## 26. Headless CMS Delivery API (2025+)

The 2025 CMS rebuild introduced headless content delivery:
- **Content Delivery APIs:** Fetch CMS content from external apps, mobile apps, or other websites
- **Multi-destination publishing:** One content source, multiple frontends
- **REST endpoints** for reading collection items with filtering and pagination
- **Use cases:** Power a mobile app from the same CMS, serve content to a React/Next.js frontend, syndicate content across multiple sites

This positions Webflow as both a visual builder AND a headless CMS provider.

---

## Quick API Reference Table

| Action | Method | Endpoint |
|---|---|---|
| List sites | GET | `/v2/sites` |
| Get site | GET | `/v2/sites/{site_id}` |
| Publish site | POST | `/v2/sites/{site_id}/publish` |
| List collections | GET | `/v2/sites/{site_id}/collections` |
| Get collection | GET | `/v2/collections/{collection_id}` |
| List items | GET | `/v2/collections/{collection_id}/items` |
| Get item | GET | `/v2/collections/{collection_id}/items/{item_id}` |
| Create item | POST | `/v2/collections/{collection_id}/items` |
| Update item | PATCH | `/v2/collections/{collection_id}/items/{item_id}` |
| Delete item | DELETE | `/v2/collections/{collection_id}/items/{item_id}` |
| Publish items | POST | `/v2/collections/{collection_id}/items/publish` |
| List forms | GET | `/v2/sites/{site_id}/forms` |
| List submissions | GET | `/v2/sites/{site_id}/forms/{form_id}/submissions` |
| List products | GET | `/v2/sites/{site_id}/products` |
| List orders | GET | `/v2/sites/{site_id}/orders` |
| List users | GET | `/v2/sites/{site_id}/users` |
| Invite user | POST | `/v2/sites/{site_id}/users/invite` |
| List pages | GET | `/v2/sites/{site_id}/pages` |
| List access groups | GET | `/v2/sites/{site_id}/accessgroups` |

**Full API docs:** https://developers.webflow.com
