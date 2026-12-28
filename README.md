# StaticForge for Cloudflare Pages

> Auto-export your WordPress site as static HTML and deploy to Cloudflare Pages on every publish/update.

[![WordPress](https://img.shields.io/badge/WordPress-5.8%E2%80%937.2-21759b?logo=wordpress&logoColor=white)](https://wordpress.org)
[![PHP](https://img.shields.io/badge/PHP-7.4%2B-777bb4?logo=php&logoColor=white)](https://www.php.net)
[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare%20Pages-Direct%20Upload-f38020?logo=cloudflare&logoColor=white)](https://pages.cloudflare.com)
[![License](https://img.shields.io/badge/License-GPL--2.0%2B-success)](https://www.gnu.org/licenses/gpl-2.0.html)
[![Version](https://img.shields.io/badge/version-1.10.4-blue)](https://github.com/gunjanjaswal/staticforge-for-cloudflare-pages/releases)
[![Author](https://img.shields.io/badge/by-Gunjan%20Jaswal-9333ea)](https://gunjanjaswal.me)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/gunjanjaswal)

A WordPress plugin that turns your install into a headless dashboard: editors keep using WordPress, but public visitors hit a static site living on Cloudflare's edge. It's fast and free, and there's no PHP or database for visitors to hit.

---

## ✨ Features

| Feature | What it means |
|---|---|
| 🌐 **Whole-site export** | Homepage, posts, pages, custom post types, taxonomy archives, author archives. All rendered to static HTML on every publish/update. |
| 🌍 **TranslatePress multilingual export** | Auto-detects [TranslatePress](https://translatepress.com/) and adds every secondary-language URL to the export, so each language renders to static HTML in the deploy. Translations live in the WP database but are rendered server-side, so the frozen HTML is already fully translated. Works with **subdirectory** mode (`/fr/`, `/de/`), the only multilingual layout one Cloudflare Pages project can serve; subdomain/separate-domain URLs are skipped (and logged) since one deploy serves one host. Opt out via `sforge_translatepress_export`. |
| 🎨 **Inlined CSS** | Every linked stylesheet is fetched and embedded inline. Each deployed page is self-contained, with no external CSS round-trips. Stylesheets that answer with HTML instead of CSS are skipped, and each stylesheet is inlined once. |
| ⚡ **Featured image fetchpriority** | Auto-marks the post's featured image with `fetchpriority="high"`, `loading="eager"`, `decoding="async"` so the browser prioritises the LCP candidate. Improves Core Web Vitals. Works with any theme using `the_post_thumbnail()`. |
| 🧠 **Built-in SEO metadata injection** | Auto-emits `<meta description>`, `robots`, `canonical`, full Open Graph (`og:type`, `og:title`, `og:description`, `og:url`, `og:image`, `article:*`, `profile:*`), Twitter Card, and rich JSON-LD schemas, all from native WP data. Auto-disables when Yoast, Rank Math, AIO SEO, SEOPress, or The SEO Framework is detected, to prevent duplicate tags. |
| 📜 **Rich JSON-LD schemas** | `WebSite` + `SearchAction`, `Organization`, `Article` (with author Person + publisher), `WebPage`, `BreadcrumbList`, `CollectionPage` for taxonomy archives, **`Person` + `ProfilePage` schema for author archives** (with avatar, bio, sameAs social links), **auto-generated `FAQPage`** from FAQ blocks or `<details><summary>`, **auto-generated `HowTo`** from HowTo blocks or "How to..." titles with ordered lists. |
| 🗺️ **Sitemap mirroring + fallback generation** | Auto-discovers `/sitemap.xml`, `/sitemap_index.xml`, `/wp-sitemap.xml`, follows children, handles CDATA-wrapped `<loc>` entries, rewrites origin URLs to your live domain, and bundles all child sitemaps in the deploy. **If origin has none**, generates a valid `<urlset>` `sitemap.xml` from the crawled URL list (with `<lastmod>`, `<changefreq>`, `<priority>`) so the live site always ships a sitemap. |
| 📝 **Editable robots.txt with auto-managed Sitemap line** | In-admin textarea. Leave blank to auto-generate, or paste your own `Allow:` / `Disallow:` rules. The `Sitemap:` line is **always auto-managed**: any directive you type is stripped and replaced with the URL that points to the actual deployed sitemap path (`sitemap.xml`, `sitemap_index.xml`, `wp-sitemap.xml`, etc.) so robots.txt never points at a dead URL. |
| 🚧 **Dashboard auto-noindex (social-aware)** | On activation, blocks the WordPress install from search engines via 4-layer enforcement: physical `Disallow: /` robots.txt at webroot (existing file backed up), `wp_robots` filter adding `noindex,nofollow` meta, `X-Robots-Tag` HTTP header on every response, and a `robots_txt` filter for the dynamic fallback. **Social/messaging scrapers** (Facebook, LinkedIn, Twitter/X, Pinterest, WhatsApp, Slack, Discord, Telegram, Apple, Reddit, Tumblr, Mastodon, Bluesky, iframely, Embedly) are explicitly allowed `/wp-content/uploads/` so og:image previews still render when shared. Plugin's own export fetches are exempt, so deployed pages remain fully indexable. Auto-restores backup robots.txt on plugin deactivation. |
| 🚫 **Real 404 page** | Each full rebuild renders your theme's 404 template and ships it as `404.html`, so Cloudflare Pages answers unknown URLs with a proper 404 status instead of the homepage. On by default. |
| 🔐 **Optional security headers** | Ships a Cloudflare Pages `_headers` file with `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN` and `Referrer-Policy: strict-origin-when-cross-origin`. Tailor it with `sforge_headers_file`. Off by default. |
| 🛡️ **noindex stripping** | Defensive removal of `noindex` / `nofollow` / `noarchive` directives from rendered HTML, so your live site stays indexable even if the dashboard is locked down. |
| ⏱ **Debounced auto-deploy** | Rapid edit clusters collapse into one deploy. Configurable 10s–3600s. |
| 🔁 **Partial rebuilds** | An edit re-renders only the pages it affects (the post, its archives, the homepage, their translations) and reuses the export cache for the rest. **Full Rebuild + Deploy** re-renders everything, and each post row has its own **Rebuild** action. Unpublished posts are pruned from the deploy. |
| 📦 **Asset bundling** | Optionally ship `/wp-content/uploads/` files inside the deploy (for hosts that block Cloudflare), bundle self-hosted fonts so they load without CORS errors (on by default), and copy any extra files or folders you list, such as a BIMI logo or `ads.txt`. |
| ✉️ **Forms that email you** | Deploys a small Cloudflare Worker that sends `[sforge_form]` submissions to your own email API (Resend, SendGrid, Postmark, Mailgun, or a custom endpoint). Honeypot always on, Cloudflare Turnstile optional. |
| 🚀 **Render origin override** | Point the crawl at `http://127.0.0.1` (or another direct host) so renders skip the CDN round-trip on big sites. |
| ↪️ **`*.pages.dev` redirect** | A small client-side snippet sends visitors on `<project>.pages.dev` to your live domain. |
| ☁️ **Cloudflare Direct Upload** | Content-addressable upload API: only changed assets re-uploaded. No Git integration needed. No build minutes consumed. |
| 📊 **Live progress UI** | Activity log auto-refreshes every 4 seconds with batch-by-batch telemetry, render percentages, and a status pill (Idle / Queued / Working). |
| 📚 **Built-in Setup Guide** | Full colour-coded walk-through inside WP admin, so there's no docs hunting. |
| 🌐 **Translation-ready** | Admin UI, Setup Guide and Help tabs use the `staticforge-for-cloudflare-pages` text domain, with a bundled `.pot` file. |

---

## 🧱 How it works

```
   WordPress (your dashboard)                    Cloudflare (your live site)
   ┌────────────────────────────────┐            ┌──────────────────────┐
   │  Editor publishes/updates post │            │                      │
   │  ↓                             │            │   Cloudflare Pages   │
   │  on:transition_post_status     │            │   ┌──────────────┐   │
   │  ↓                             │            │   │ /            │   │
   │  wp_schedule_single_event      │            │   │ /post-slug/  │   │
   │  (debounce 120s)               │            │   │ /category/.. │   │
   │  ↓                             │            │   │ /author/..   │   │
   │  Crawl URL list                │            │   │ /sitemap.xml │   │
   │  ↓                             │            │   │ /robots.txt  │   │
   │  Render via wp_remote_get      │  Direct    │   └──────────────┘   │
   │  ↓ (inject SEO + schemas)      │  Upload    │                      │
   │  ↓ (inline CSS, rewrite URLs)  │  API       │                      │
   │  ↓ (strip noindex)             │            │                      │
   │  Mirror sitemap & robots.txt   │            │   ① upload-token     │
   │  ↓                             │ ─────────► │   ② check-missing    │
   │  Hash each file (SHA-256)      │            │   ③ assets/upload    │
   │  ↓                             │            │   ④ deployments      │
   │  POST manifest + branch        │            │   (multipart)        │
   └────────────────────────────────┘            └──────────────────────┘
```

---

## 📦 Installation

### From WordPress.org

WP Admin → **Plugins → Add New** → search for *StaticForge for Cloudflare Pages* → **Install** → **Activate**. Or grab it from the [plugin page](https://wordpress.org/plugins/staticforge-for-cloudflare-pages/).

### From source

```bash
cd wp-content/plugins
git clone https://github.com/gunjanjaswal/staticforge-for-cloudflare-pages.git
```

### Or via WP Admin

1. Download/clone, zip the `staticforge-for-cloudflare-pages/` folder.
2. WP Admin → **Plugins → Add New → Upload Plugin** → choose zip.
3. **Activate**.

---

## 🚀 Quick Start

> Open the in-plugin **Setup Guide** (`StaticForge for Cloudflare Pages → Setup Guide`) for a richer walk-through with colour-coded sections. Six steps below are the executive summary.

### 1️⃣ Create a Cloudflare Pages project (Direct Upload)

- [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create application** → **Pages** tab → **Upload assets**.
- Project name: lowercase slug (e.g. `mysite`). Becomes `https://mysite.pages.dev`.
- Drag-drop a placeholder `index.html` to seed it. Plugin overwrites on first real deploy.

### 2️⃣ Create an API Token

- Top-right avatar → **My Profile → API Tokens** → **Create Token** → custom token.
- Permission: `Account → Cloudflare Pages → Edit`.
- Account Resources: include your account.
- **Copy the token**. It's shown once.

### 3️⃣ Find your Account ID

- CF Dashboard → Workers & Pages overview → right sidebar → **Account ID** (32-char hex).

### 4️⃣ Configure the plugin

| Field | Value |
|---|---|
| **Account ID** | from step 3 |
| **API Token** | from step 2 |
| **Pages Project** | slug only (`mysite`), NOT `mysite.pages.dev` |
| **Branch** | `main` for production |
| **Public Site URL** | `https://mysite.pages.dev` (testing) → `https://example.com` (after DNS cutover) |
| **Post Types** | `post`, `page`, your CPTs |
| **Inline CSS** | ☑ |
| **Inject SEO meta** | ☑ (auto-disables if SEO plugin detected) |
| **Auto-deploy** | ☑ |
| **Debounce** | `120` |

### 5️⃣ First deploy

Click **Test Connection** → expect ✅ → click **Full Rebuild + Deploy** → watch live log. After that, **Rebuild Changed + Deploy** (and auto-deploy) only re-renders what changed.

Final entry:
```
Deploy OK [<deployment-id>]  https://<id>.<project>.pages.dev
```

### 6️⃣ DNS cutover (optional, when verified)

```
@      CNAME  <project>.pages.dev   (proxied)
www    CNAME  <project>.pages.dev   (proxied)
dashboard A   <origin-ip>            (proxied; CF terminates SSL)
```

Then update the plugin's **Public Site URL** to your final domain → **Save** → **Full Rebuild + Deploy** so canonicals + sitemap entries point to the live host.

---

## 🧠 SEO injection details

When no third-party SEO plugin is detected, **StaticForge for Cloudflare Pages** automatically emits a complete SEO baseline into every page's `<head>`:

### Standard meta + social
- `<meta name="description">`: derived from `post_excerpt` → trimmed `post_content` → bio for authors → term description for taxonomies → site tagline as fallback
- `<meta name="robots" content="index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1">`
- `<link rel="canonical">`
- **Open Graph**: `og:type`, `og:title`, `og:description`, `og:url`, `og:site_name`, `og:locale`, `og:image` (with width/height/alt), `article:published_time`, `article:modified_time`, `article:author`, `article:section`, `article:tag`, `profile:first_name`, `profile:last_name`, `profile:username`
- **Twitter Card**: `summary_large_image` when image available, `twitter:title`, `twitter:description`, `twitter:image`, `twitter:creator`

### JSON-LD schemas

| Page type | Schemas emitted |
|---|---|
| Homepage / Front page | `WebSite` + `SearchAction`, `Organization` |
| Single post | `Article` (with `author` Person, `publisher` Organization, image, dates, articleSection, keywords), `BreadcrumbList`, **`FAQPage`** (auto), **`HowTo`** (auto) |
| Static page / Custom post type | `WebPage` (with `primaryImageOfPage`, dates), `BreadcrumbList`, **`FAQPage`** (auto), **`HowTo`** (auto) |
| **Author archive** | **`Person`** (display name, URL, bio, avatar `ImageObject` 256×256, `sameAs` social links from user_url + twitter/facebook/linkedin/instagram/youtube/github user meta) **+ `ProfilePage`** (linked via `mainEntity` to the Person), `BreadcrumbList` |
| Taxonomy / Category / Tag archive | `CollectionPage`, `BreadcrumbList` |

### Auto-detected FAQ + HowTo

* **FAQPage** is emitted when the post contains:
  * a Yoast FAQ block (`yoast/faq-block`),
  * a Rank Math FAQ block (`rank-math/faq-block`),
  * a SEOPress FAQ block (`seopress/faq-block`),
  * **OR** native HTML5 `<details><summary>Question</summary>Answer</details>` blocks anywhere in the content.
* **HowTo** is emitted when the post contains:
  * a Yoast HowTo block (`yoast/how-to-block`),
  * a Rank Math HowTo block (`rank-math/howto-block`),
  * **OR** the title starts with "How to" / "How To" + the post has a `<ol>` with 3+ list items.

Filter `sforge_faq_items` / `sforge_howto_data` to override the auto-detection results.

### Auto-disable safety (two-tier dedup)

We split detection into **general SEO plugins** (handle everything: meta + og + schema) and **schema-only plugins** (handle only JSON-LD).

**Tier 1: General SEO plugin detected → ALL our injection paused** (would duplicate everything):

- Yoast SEO (free + Premium, new + legacy)
- Rank Math (multiple class checks)
- All in One SEO Pack (v4+ and legacy)
- SEOPress
- The SEO Framework
- Slim SEO
- Squirrly SEO
- SmartCrawl
- WP Meta SEO

**Tier 2: Schema-only plugin detected → only our JSON-LD paused, meta+og+twitter still emit**:

- Schema & Structured Data for WP & AMP (saswp, by Magazine3)
- Schema Pro (by Brainstorm Force)
- WPSSO Core
- Schema (by Hesham)
- Schema App
- Magazine3 Schema variants

Override via the **"Force full injection anyway"** checkbox in settings. Useful if you want only some of our tags but understand you may need to disable parts of the other plugin to avoid duplicates.

Extend detection via filters: `sforge_seo_competing_plugin` (general SEO) or `sforge_schema_competing_plugin` (schema-only).

---

## 🗺️ Sitemap generator (controls)

The plugin handles sitemaps two ways and you have full control:

### When origin already has a sitemap

If `sitemap.xml`, `sitemap_index.xml`, or `wp-sitemap.xml` is reachable on your origin, the plugin **mirrors** it: fetches each XML file (including child sitemaps from sitemap-index entries, with CDATA-wrapped `<loc>` support), rewrites WP origin URLs to your Public Site URL, and bundles all of them in the deploy at their original paths.

The mirror also scrubs leftover dashboard references:

* `<?xml-stylesheet ... ?>` directives are removed (Yoast/Rank Math typically point them at `/wp-content/plugins/.../*.xsl` on the origin. Search engines ignore XSL anyway, and stripping it stops the dashboard host from appearing in browser-rendered sitemaps).
* Both `https://dashboard.example.com` **and** protocol-relative `//dashboard.example.com` host references inside the XML are rewritten to your live host.

Activity log entry: `Sitemap mirrored from origin: sitemap.xml, sitemap-pages.xml, ...`

### When origin has no sitemap

The plugin **generates** `sitemap.xml` from your settings, independently of Export Scope, so you can list URLs in the sitemap that aren't exported and vice versa. Configure at **StaticForge for Cloudflare Pages → Settings → Sitemap Generator**:

| Setting | Effect |
|---|---|
| **Post Types** | Multi-checkbox per public post type. Default `post` + `page`. All published items + the post type archive URL get listed. |
| **Include Homepage** | Adds `home_url('/')` and the posts page (if separate) with priority `1.0`. |
| **Include Taxonomy archives** | All public taxonomies' term archives: categories, tags, custom taxonomies. |
| **Include Author archives** | Authors with at least one published post. |
| **Split into multiple files** | When ON, `sitemap.xml` becomes a `<sitemapindex>` referencing per-type sub-sitemaps (`sitemap-post.xml`, `sitemap-page.xml`, `sitemap-authors.xml`, `sitemap-taxonomy-category.xml`, etc.). Cleaner for large sites. |

Each `<url>` entry carries `<loc>` (rewritten to public URL), `<lastmod>` (resolved via `get_post_modified_time` for permalinks), `<changefreq>weekly</changefreq>`, `<priority>` (`1.0` home / `0.7` other).

Activity log entries:
- `Sitemap generated locally (single mode): 449 URLs across 4 groups, 1 file(s).`
- `Sitemap generated locally (split mode): 449 URLs across 4 groups, 5 file(s).`
- `Sitemap fallback skipped: no post types / archives selected in Sitemap Generator settings.` (warning if you've unticked everything)

### Filter

`sforge_sitemap_groups` exposes the grouped URL list:

```php
add_filter( 'sforge_sitemap_groups', function ( $groups ) {
    $groups['custom'][] = [ 'url' => 'https://example.com/landing/', 'lastmod' => '' ];
    return $groups;
} );
```

---

## 🌍 Multilingual (TranslatePress)

TranslatePress keeps translations in the WordPress database and renders them server-side per request. Because StaticForge captures each page through `wp_remote_get`, the **frozen HTML is already fully translated**, and the database is never needed on the live static site. The only gap is URL discovery: the crawler enumerates default-language permalinks only.

StaticForge closes that gap automatically. When TranslatePress is active, it expands the export URL list with every secondary-language URL TranslatePress would serve (using TP's own URL converter, so the permalink mode is honoured):

- **Subdirectory mode** (`example.com/fr/`, `example.com/de/`): fully supported. Every language renders to static HTML and ships in the one deploy. Language-switcher links and `hreflang` tags already present in the rendered HTML resolve to the now-existing static paths.
- **Subdomain / separate-domain mode** (`fr.example.com`): **skipped on purpose.** A single Cloudflare Pages project serves one hostname, so per-subdomain content can't come from one deploy. StaticForge logs a notice telling you to switch TranslatePress to subdirectory mode. (Alternatively, run a separate export + separate Pages project per subdomain.)

No configuration needed. It activates when TranslatePress is detected. To turn it off:

```php
add_filter( 'sforge_translatepress_export', '__return_false' );
```

Activity-log entry: `TranslatePress: added 1347 secondary-language URL(s) across 3 language(s) to the export.`

> **Note on forms:** static pages have no PHP/WordPress runtime, so contact forms (Contact Form 7, WPForms, Gravity Forms) won't submit on the deployed site. Their AJAX/REST endpoint doesn't exist on Cloudflare Pages. Use the built-in `[sforge_form]` (see *Forms* below), or point forms at another static-friendly backend (Formspree, Basin, Web3Forms). StaticForge only rewrites your exact WordPress host, so a form posting to a *different* hostname is left untouched and keeps working.

---

## ✉️ Forms (email on submit)

A static site can't process a POST, and the Direct Upload deploy can't run Pages Functions. So StaticForge deploys a small standalone Cloudflare Worker that takes the submitted fields and passes them to your own email API.

1. Under **Settings → Forms (email on submit)**, tick **Enable forms** and pick an **Email provider**: Resend, SendGrid, Postmark, Mailgun, or *Custom / other*. The endpoint, auth header and request body template are prefilled, and you can edit them. Set your real `to:` / `from:` address in the body template.
2. **Save Settings**, then paste your email API key into **Form Handler Deployment** and click **Deploy form handler**. The key is stored as a Worker secret. It's never written into the page or sent to the browser.
3. Drop `[sforge_form]` into any page and redeploy.

The shortcode renders a name / email / message form. You can change the text with `button`, `success` and `error` attributes. A honeypot is always on, and ticking **Spam protection (Turnstile)** adds a Cloudflare Turnstile check.

Deploying the handler needs your API token to also carry **Account · Workers Scripts · Edit**, plus a free `workers.dev` subdomain on the account. The rest of the plugin needs neither.

---

## 🔌 Clean `/wp-content/` URLs (advanced)

By default the plugin keeps `<origin>/wp-content/...` URLs (theme CSS/JS, plugin assets, uploads) pointing at your WordPress origin so those assets keep working without bundling multi-gigabyte folders in every deploy. That means structured data such as `og:image`, JSON-LD `image` / `logo` / `thumbnailUrl`, and HTML `<img src>` / `srcset` will still reference your **dashboard host** on the deployed site.

If you want fully clean URLs on the live site:

1. Set up a proxy that forwards `/wp-content/*` requests from your live host to the dashboard.
2. Toggle **Export Scope → Rewrite `/wp-content/` URLs** in the plugin settings.

### Option A: Cloudflare Worker (recommended)

Cloudflare Dashboard → **Workers & Pages → Create application → Workers** → Hello World template → deploy → **Edit code**:

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    if (url.pathname.startsWith('/wp-content/')) {
      url.hostname = 'dashboard.example.com';
      return fetch(url, request);
    }
    return fetch(request);
  }
};
```

Replace `dashboard.example.com` with your actual WordPress host.

Worker → **Settings → Triggers → Add route**:
```
example.com/wp-content/*
www.example.com/wp-content/*
```

Tick **Rewrite `/wp-content/` URLs** in plugin settings → **Full Rebuild + Deploy**.

### Option B: Nginx / Apache reverse proxy

```nginx
# Nginx, on the live host
location /wp-content/ {
    proxy_pass         https://dashboard.example.com;
    proxy_set_header   Host dashboard.example.com;
    proxy_ssl_server_name on;
}
```

```apache
# Apache, on the live host
<Location "/wp-content/">
    ProxyPass         "https://dashboard.example.com/wp-content/"
    ProxyPassReverse  "https://dashboard.example.com/wp-content/"
</Location>
```

### Verify before flipping the toggle

```bash
curl -I https://example.com/wp-content/uploads/some-file.jpg
# Expect HTTP/2 200 with image content-type
```

If that returns 200, tick the toggle, redeploy, view source of any post. `og:image`, JSON-LD `image`/`logo`/`thumbnailUrl`, and every `<img src>` will reference your live host instead of the dashboard.

> ⚠ **If the toggle is on but no proxy is set up:** every image / theme stylesheet / plugin script on the live site will 404. Run the curl test first.

---

## 📜 robots.txt for the live site

The plugin ships its own `robots.txt` to your Cloudflare Pages site root, **independent** of your dashboard's robots.txt (which can stay locked down):

- **Auto-generated default**: `User-agent: * / Allow: / / Sitemap: https://example.com/<active-sitemap-path>`
- **Editable**: in-admin textarea on the settings page. Leave blank for default, or paste your own `Allow:` / `Disallow:` rules.
- **Auto-managed Sitemap line**: any `Sitemap:` directive you type into the textarea is stripped and replaced with the URL pointing at the actually-deployed sitemap path. So if Yoast emits `/sitemap_index.xml`, your robots.txt always says `Sitemap: https://example.com/sitemap_index.xml` even if you typed `/sitemap.xml`. Guarantees the link is never broken.

```
# Your custom rules, preserved verbatim
User-agent: *
Disallow: /preview/
Disallow: /staging/

User-agent: GPTBot
Disallow: /

# Plugin auto-appends the correct one based on the deployed primary sitemap:
Sitemap: https://example.com/sitemap_index.xml
```

---

## 🗺️ Sitemap mirroring

On every deploy, the plugin:

1. Tries `/sitemap.xml`, `/sitemap_index.xml`, `/wp-sitemap.xml` against your origin.
2. For each that returns valid XML, parses `<loc>` entries, including those wrapped in `<![CDATA[...]]>`.
3. Follows sitemap-index references → fetches every child sitemap.
4. Rewrites origin URLs inside the XML payloads to your Public Site URL.
5. Bundles them all in the deploy at their original paths.

Search engines crawling your live site see correctly-formed canonical URLs.

---

## ⚙️ Configuration reference

| Setting | Default | Notes |
|---|---|---|
| Account ID | (empty) | 32-char hex from Cloudflare. |
| API Token | (empty) | Permission: `Account · Cloudflare Pages · Edit`. |
| Pages Project | (empty) | Slug, not the URL. |
| Branch | `main` | `main` = production, anything else = preview. |
| Public Site URL | (empty) | Used for URL rewriting in HTML/XML. |
| Post Types | `post`, `page` | All public types selectable. |
| Include Homepage | ☑ | |
| Include Taxonomies | ☑ | All public taxonomies + their term archives. |
| Include Authors | ☑ | Authors with at least one published post. |
| Inline CSS | ☑ | Embeds external `<link>` stylesheets as `<style>`. |
| Redirect `*.pages.dev` to live host | ☑ | Client-side redirect. Skipped when Public Site URL is itself a `.pages.dev` URL. |
| Security headers | ☐ | Ships a `_headers` file with baseline security headers. |
| 404 page | ☑ | Exports your theme's 404 template as `404.html`. |
| Rewrite `/wp-content/` URLs | ☐ | Only with a proxy for `/wp-content/*` on the live host. |
| Bundle `/wp-content/uploads/` into deploy | ☐ | Ships referenced uploads inside the deploy. |
| Bundle self-hosted fonts | ☑ | Ships `@font-face` fonts from your host so they load same-origin. |
| Extra paths to include | (empty) | One path per line, relative to the WordPress root or `wp-content/`. |
| Featured image priority | ☑ | `fetchpriority="high"` on the featured image. |
| Render origin override | (empty) | e.g. `http://127.0.0.1`. Leave blank to fetch through your public URL. |
| Inject SEO meta | ☑ | Auto-disabled when an SEO plugin is detected. |
| Force SEO injection | ☐ | Force-emit even with SEO plugin active. |
| Profile schema (author pages) | ☑ | Person + ProfilePage JSON-LD on author archives. |
| Block dashboard from search engines | ☑ | The 4-layer noindex on the WordPress install. |
| Auto-deploy | ☑ | On publish/update of selected types. |
| Debounce | `120` sec | Min 10, max 3600. |
| Export Folder | `sforge-export` | Inside `wp-content/uploads/`. |
| robots.txt | auto | Custom textarea; `Sitemap:` auto-appended. |
| Sitemap Generator | `post`, `page` + homepage, taxonomies, authors; single file | Used only when the origin has no sitemap. |
| Forms | off | See *Forms* above. |

---

## 🪝 Filters

| Filter | Purpose |
|---|---|
| `sforge_url_list` | Modify the list of URLs to export. Receives an array of absolute URLs. |
| `sforge_translatepress_export` | Return `false` to disable the built-in TranslatePress language-URL expansion. |
| `sforge_sitemap_candidates` | Modify the sitemap discovery URL list. |
| `sforge_seo_inject` | Final say on whether our SEO tags emit on a given request. |
| `sforge_seo_inject_schema` | Final say on whether our JSON-LD block emits (meta+og still emit independently). |
| `sforge_seo_competing_plugin` | Add custom detection for general SEO plugins → skips ALL our injection. |
| `sforge_schema_competing_plugin` | Add custom detection for schema-only plugins → skips only our JSON-LD. |
| `sforge_faq_items` | Override the auto-detected FAQ items (`[ ['question'=>'…','answer'=>'…'], … ]`). |
| `sforge_howto_data` | Override the auto-detected HowTo data (`['name'=>'…','steps'=>[ ['name'=>'…','text'=>'…'], … ]]`). |
| `sforge_headers_file` | Change the contents of the `_headers` file shipped when Security headers is on. |
| `sforge_profile_schema_emit` | Return `false` to stop the author-archive Person + ProfilePage schema. |
| `sforge_profile_schema_data` | Modify the author-archive schema graph. |
| `sforge_profile_same_as` | Modify the `sameAs` social links for an author. |
| `sforge_sslverify` | Disable SSL verification for self-fetch (`__return_false`). Useful if origin cert is invalid during migration. |

```php
add_filter( 'sforge_url_list', function ( $urls ) {
    $urls[] = home_url( '/landing/' );
    return $urls;
} );

// Treat your own bespoke SEO plugin as a competitor to skip our injection on its pages.
add_filter( 'sforge_seo_competing_plugin', function ( $detected ) {
    return $detected || class_exists( 'My_Custom_SEO' );
} );
```

---

## 🛠 Troubleshooting

Grouped by where it happens. The `code-styled` phrases are the exact **Activity Log** messages, so you can match what you see to the fix.

### Login & DNS cutover

<details>
<summary><b>After DNS cutover, wp-admin bounces to the live site / can't log in / can't redeploy</b></summary>

**Symptom:** clicking into wp-admin lands you on the *public* host's login, e.g.
`https://example.com/wp-login.php?redirect_to=https%3A%2F%2Fdashboard.example.com%2Fwp-admin%2F...`, but `example.com` is now the static Cloudflare site with no WordPress on it, so login fails and you can't reach the plugin to redeploy.

**Cause:** WordPress's own **WP Address** (`siteurl`) / **Site Address** (`home`) still point at the public host (`example.com`) instead of your dashboard host (`dashboard.example.com`). WordPress builds the login URL from `siteurl`, so it sends you to the static site.

**Fix:** pin both to the dashboard host in `wp-config.php` (add these just above `/* That's all, stop editing! Happy publishing. */`):

```php
define( 'WP_HOME',    'https://dashboard.example.com' );
define( 'WP_SITEURL', 'https://dashboard.example.com' );
```

Save, then log in from a **private/incognito window** (so stale cookies don't fight you) at `https://dashboard.example.com/wp-admin`.

**This split is correct and required:** WordPress lives on `dashboard.example.com`; the plugin's **Public Site URL** stays `https://example.com`. The renderer rewrites the dashboard host → Public Site URL in the export, so the static site still shows clean `example.com` links. Leave the plugin's Public Site URL as the public host. Only WordPress's own two addresses move to the dashboard subdomain.
</details>

### Setup & connection (Test Connection)

<details>
<summary><b><code>Test FAIL: Account ID, API token and project name are required</code></b></summary>

One of the three credential fields is blank. Fill Account ID, API Token, and Pages Project, **Save**, then test again.
</details>

<details>
<summary><b><code>Test FAIL: Project not found</code></b></summary>

You typed the full `name.pages.dev` URL into the **Pages Project** field. Use the slug only (e.g. `mysite`). Also confirm the project lives in the *same* Cloudflare account whose Account ID you pasted.
</details>

<details>
<summary><b><code>Test FAIL</code> with an authentication / HTTP 403 message</b></summary>

The API token is wrong, expired, or under-scoped. Create one with exactly **Account · Cloudflare Pages · Edit** and *Account Resources* including the right account, re-paste it (shown only once at creation), and **Save**.
</details>

<details>
<summary><b><code>Upload token request failed: ...</code></b></summary>

The connection can test OK with a read-only token, but deploying needs write access. Recreate the token with **Cloudflare Pages · Edit** (not Read).
</details>

### Rebuild won't start or won't finish

<details>
<summary><b>"Full Rebuild + Deploy" or auto-deploy does nothing, no new log lines</b></summary>

The rebuild runs on a WordPress scheduled event a few seconds after you click, so it depends on **WP-Cron**. If `DISABLE_WP_CRON` is defined, or the site gets almost no traffic, the event may never fire. You'll see `Full rebuild queued (manual).` but never `Full rebuild started.` Load any front-end page to nudge WP-Cron, or run a real system cron hitting `wp-cron.php` every minute.
</details>

<details>
<summary><b><code>No URLs to export. Check post type / scope settings.</code></b></summary>

No post types are ticked under **Export Scope**, or nothing is published in the selected types. Tick at least one post type (and/or Homepage / Taxonomies / Authors) and confirm you have published content.
</details>

<details>
<summary><b><code>Render fail &lt;url&gt;: HTTP 401 / 403 / 5xx</code></b></summary>

The plugin fetches your own URLs via `wp_remote_get`. A handful of failures is harmless; many means the site is blocking itself: HTTP basic auth, an IP allow-list, an aggressive WAF, Cloudflare "Under Attack" mode, or a coming-soon / maintenance plugin. Let the origin fetch itself (or pause the blocker during deploys). For an invalid / self-signed origin cert during migration, add `add_filter( 'sforge_sslverify', '__return_false' );`.
</details>

<details>
<summary><b><code>Nothing rendered, deploy skipped.</code></b></summary>

Every page failed to render, so there was nothing to upload. Almost always the same self-fetch block as above. Check the `Render fail` lines just above it for the HTTP code.
</details>

<details>
<summary><b>Stuck on <code>Manifest: ... files</code> / <code>Hashing files...</code></b></summary>

Upload step ran out of PHP memory or hit max execution time. Plugin already requests `set_time_limit(0)` and 512 MB but shared hosts may override. Raise `php.ini` `memory_limit` (256–512 MB) and `max_execution_time`. Plugin uses 100-file / 25 MiB batches by default.
</details>

### Deploy step errors (Cloudflare API)

<details>
<summary><b><code>Deployment failed: Request body is incorrect</code></b></summary>

Older plugin builds sent the deployment POST as URL-encoded form. v1.0.0+ sends `multipart/form-data` which Cloudflare requires. Update the plugin.
</details>

<details>
<summary><b><code>Asset upload failed: ...</code> or <code>Skipping ... exceeds Cloudflare's 25 MiB per-file limit</code></b></summary>

Cloudflare Pages rejects any single file over **25 MiB**. The plugin checks sizes before uploading, names the oversized file in the log, skips it and deploys everything else. Host big videos or PDFs elsewhere. If the skipped file is an exported HTML page, a missing stylesheet that answers with an HTML page is the usual cause; with Elementor, run **Elementor → Tools → Regenerate CSS & Data**. When Cloudflare returns an error without a JSON body, the log shows the HTTP status (for example `HTTP 413 Payload Too Large`). A network timeout on a big batch can also cause this; re-run the deploy.
</details>

<details>
<summary><b><code>Deployment failed: ...</code> (other messages)</b></summary>

A Cloudflare-side rejection. The exact reason is quoted in the log. Common cause: more than **20,000 files** in one deployment (CF Pages free-tier limit). Trim Export Scope, or split a very large site.
</details>

<details>
<summary><b><code>check-missing failed: ...</code></b></summary>

A transient Cloudflare API hiccup or token problem mid-deploy. Re-run **Full Rebuild + Deploy**; if it persists, re-test the connection (the token may have been revoked).
</details>

### Live site looks wrong

<details>
<summary><b>Images broken on deployed site (or only <em>some</em> show)</b></summary>

Plugin keeps `/wp-content/*` URLs pointing at your origin. Ensure the origin's SSL cert is valid, or proxy that subdomain through Cloudflare so CF terminates a fresh edge cert. If your host blocks Cloudflare (520/522 on `/wp-content/uploads/*`), tick **Bundle `/wp-content/uploads/` into deploy** instead so images ship inside the static deploy.

If only *some* images are broken right after a DNS cutover, it's usually a stale deploy combined with the **wrong Site Address** (see *Login & DNS cutover* above). Fix that, then **Full Rebuild + Deploy**.
</details>

<details>
<summary><b><code>&lt;project&gt;.pages.dev</code> doesn't redirect to my domain</b></summary>

The redirect is a client-side JS snippet (the Direct Upload API can't run `_worker.js` / Functions), so `curl -I` won't show it. Test in a real browser. It only fires when **Public Site URL** is a real domain (not a `.pages.dev` URL) and the **Redirect `*.pages.dev` to live host** toggle is on.
</details>

<details>
<summary><b>Live site shows <code>noindex</code></b></summary>

Don't tick **Settings → Reading → "Discourage search engines"** on the dashboard. It causes SEO plugins to also flag the sitemap. Plugin defensively strips noindex meta during export, but turn the toggle off to be safe.
</details>

<details>
<summary><b>Contact forms don't send on the live site</b></summary>

Cloudflare Pages is static, with no PHP / WordPress runtime, so anything posting to `admin-ajax.php` or `/wp-json/` (Contact Form 7, WPForms, Gravity Forms) silently fails. Use the built-in `[sforge_form]` with its Worker handler (see *Forms*), or point the form at another static-friendly endpoint (Formspree, Basin, Web3Forms). A form posting to a *different* host is left untouched and keeps working.
</details>

<details>
<summary><b>Duplicate SEO meta or schema in HTML</b></summary>

Means an SEO plugin we don't auto-detect is also injecting tags. Either: (a) untick **Inject SEO meta** in settings, or (b) extend detection via the `sforge_seo_competing_plugin` / `sforge_schema_competing_plugin` filter.
</details>

<details>
<summary><b>FAQ / HowTo schema not appearing</b></summary>

FAQ schema needs Yoast / Rank Math / SEOPress FAQ blocks **or** `<details><summary>Question</summary>Answer</details>` markup in the content. HowTo needs a Yoast or Rank Math HowTo block, **or** a title starting with "How to" + a numbered list with 3+ items. Override with the `sforge_faq_items` / `sforge_howto_data` filters.
</details>

<details>
<summary><b>A BIMI logo (or other unlinked file) is missing from the deploy</b></summary>

The crawler only finds files that are linked from your rendered pages, so anything nothing links to never gets discovered. A BIMI logo is the classic case: your DNS record points straight at it, no page references it. The same goes for `ads.txt`, `apple-app-site-association`, a domain-verification file, `security.txt`, or a PDF you only share by direct link.

List its path in **Export Scope → Extra paths to include** (one path per line, relative to your WordPress root) and it's copied straight off disk into the deploy. For a tidy `/.well-known/bimi/logo.svg` URL, create a `.well-known/bimi/` folder in your WordPress root, drop the SVG in, and add `.well-known/bimi/logo.svg`. Or put it in uploads (`wp-content/uploads/bimi/logo.svg`) and point your DNS record at that URL instead, since BIMI accepts any location. Full Rebuild + Deploy, then set the record's location to the final URL.

BIMI-specific: the SVG must be the "SVG Tiny Portable/Secure" profile providers require, and a VMC certificate's URL goes in the record's `a=` tag. The plugin just makes sure the file is there to fetch.
</details>

### Sitemaps & multilingual

<details>
<summary><b>Sub-sitemaps missing on deploy</b></summary>

v1.0.0+ handles CDATA-wrapped `<loc>` URLs inside sitemap-index files. Earlier builds skipped them. Update + redeploy.
</details>

<details>
<summary><b><code>Sitemap fallback skipped: no post types / archives selected</code></b></summary>

Your origin exposes no sitemap, so the plugin tried to generate one, but everything is unticked under **Sitemap Generator**. Tick at least one post type / Homepage / Taxonomies / Authors.
</details>

<details>
<summary><b><code>Sitemap fallback returned no files.</code></b></summary>

The generator ran but matched no published URLs. Confirm you have published content in the selected sitemap post types.
</details>

<details>
<summary><b>TranslatePress languages aren't on the live site</b></summary>

If the log notes secondary languages are on **separate subdomains / domains**, that's expected, because one Cloudflare Pages project serves one hostname. Switch TranslatePress to **subdirectory** mode (`/fr/`, `/de/`) and redeploy; all languages then ship in the one deploy.
</details>

<details>
<summary><b><code>Bundle uploads enabled, but no /wp-content/uploads/ references found</code></b></summary>

An image optimiser is swapping image URLs with JavaScript (e.g. EWWW **Lazy Load** or **Easy IO**), so the real URLs aren't in the rendered HTML for the bundler to find. Turn off the JS lazy-load / Easy-IO feature (keep the compression) and rebuild.
</details>

### Limits & frequency

<details>
<summary><b>Hit ~100 deployments per day</b></summary>

Free tier soft cap. Raise the **Debounce** setting from 120 to 600+ so bulk edits collapse into fewer deploys.
</details>

---

## 🧪 Limits

| Resource | Limit |
|---|---|
| Files per deployment | 20,000 (Cloudflare Pages free tier) |
| Single file size | 25 MiB (Cloudflare Pages) |
| Deployments per day | ~100 soft cap (Cloudflare Pages free tier) |
| Bandwidth / requests | unlimited |

---

## 📝 Changelog

### 1.10.4

- Fix: stylesheets with a media attribute, such as print styles, keep it when they are inlined. They were being applied to every screen.

### 1.10.3
- Moved the "Tested up to" value out of the main plugin file. It now lives only in readme.txt, as WordPress.org requires. No feature changes.

### 1.10.2
- Security: the saved Cloudflare API token is no longer printed into the settings page. Leave the field blank to keep it, or type a new one to replace it.

### 1.10.1
- Security: font and upload bundling now only picks up real font and media file paths, so links in post or comment content can no longer pull other files from your server into the deploy.
- Fix: the live activity log now filters messages the same way the page does on first load.
- Fix: the [sforge_form] shortcode escapes its message text more strictly inside its inline script.

### 1.10.0
- New: the export now includes a real `404.html`. Without one, Cloudflare Pages treats the site as a single-page app and answers every unknown URL with the homepage and a 200 status, so broken links and old URLs look like live pages to visitors and to Google. Each full rebuild now renders a made-up URL through your theme's 404 template and saves it as `404.html` at the export root, and a partial rebuild adds it if it is missing. Cloudflare then serves it with a proper 404 status. If the 404 page cannot be rendered the rebuild logs it and carries on. On by default; untick "404 page" in Settings to turn it off.

### 1.9.1
- Tested and confirmed compatible with WordPress 7.1.4.

### 1.9.0
- New: optional security headers. Tick it in Settings and every deploy ships a Cloudflare Pages `_headers` file that sends X-Content-Type-Options: nosniff, X-Frame-Options: SAMEORIGIN and Referrer-Policy: strict-origin-when-cross-origin for the whole site. Cloudflare Pages reads the file natively, and developers can tailor it with the `sforge_headers_file` filter. Off by default.

### 1.8.5
- Docs: added an FAQ (readme + in-plugin Help) for the "my page is huge and blows past the 25 MiB limit" case: why a missing stylesheet that soft-404s to an HTML page causes it, Elementor's Google-fonts cache being the usual trigger, and the **Elementor → Tools → Regenerate CSS & Data** step to restore the missing file. Documentation only; the code fix shipped in 1.8.4.

### 1.8.4
- Fix: the **Inline CSS** option now refuses to inline a stylesheet URL that returns HTML instead of CSS. A missing stylesheet often "soft-404s": the server answers with a 200 status and a full HTML page rather than a real 404. The classic case is Elementor's cached Google-fonts CSS (`.../uploads/elementor/google-fonts/css/roboto-<host>.css`): when that cache is regenerated under a different hostname the old file no longer exists, so the site returns the homepage for it. The plugin was embedding that entire HTML page into a `<style>` block as if it were CSS, and with several such files on a page the exported HTML ballooned to tens of megabytes, well past Cloudflare's 25 MiB per-file limit. Fetched stylesheets are now validated by content type and content, and anything that is actually HTML is skipped (the original `<link>` is left in place). If you hit this, also regenerate Elementor's font cache (Elementor → Tools → Regenerate CSS & Data) so the missing file comes back.

### 1.8.3
- Fix: the **Inline CSS** option no longer inlines the same stylesheet more than once. Page builders such as Elementor emit the same `<link rel="stylesheet">` many times over, and the plugin was embedding the full CSS body into every occurrence, for example inlining WordPress core's 131 KB block-library stylesheet 15 times on a single page, ballooning the HTML into megabytes and, on heavy pages, past Cloudflare's 25 MiB per-file limit. Each unique stylesheet is now inlined once and the duplicate `<link>` tags are dropped. Rendered pages look identical; on a real Elementor homepage this cut the exported HTML by roughly 5x.

### 1.8.2
- Fix: oversized files no longer break a deploy with a cryptic "Asset upload failed: unknown". Cloudflare Pages rejects any single file above 25 MiB; the plugin now checks file sizes before uploading, names the offending file and its size in the activity log ("Skipping ... exceeds Cloudflare's 25 MiB per-file limit"), skips it, and deploys everything else instead of failing the whole run.
- Improved: when Cloudflare returns an error without its usual JSON body (a 413, a 5xx, a gateway timeout), the log now shows the HTTP status (e.g. "Asset upload failed: HTTP 413 Payload Too Large") instead of a bare "unknown", so the real cause is visible.
- Docs: updated the deploy-error FAQ (readme + in-plugin Help) to cover the new messages and where to host files that are too big for Cloudflare Pages.

### 1.8.1
- Docs: added an FAQ on shipping files that aren't linked from any page (a BIMI logo, `ads.txt`, `security.txt`, `apple-app-site-association`, a domain-verification file) using the existing **Extra paths to include** setting. Covers where to place a BIMI SVG for a `/.well-known/bimi/` URL and the SVG-profile / VMC gotchas that are on you rather than the plugin. Documentation only; no code changes.

### 1.8.0
- New: **Forms that email you on submit.** A static site can't process a POST, and the Direct Upload deploy can't run Cloudflare Functions, so a contact form has always meant reaching for an outside service. StaticForge now deploys a tiny standalone Cloudflare Worker for you that takes the submitted fields and hands them to your own email API. It's email-API-agnostic: pick a preset for Resend, SendGrid, Postmark or Mailgun (or wire up any other endpoint under "Custom"), and it fills in the endpoint, auth header and a request-body template you can edit. Your API key is stored as a Worker secret, never written into the page or sent to the browser. Drop `[sforge_form]` into any page to render a name/email/message form pointed at the handler. A honeypot is always on, and Cloudflare Turnstile is a one-tick add for real spam protection. New classes `SFORGE_Forms` and `SFORGE_Worker_Deployer`; new Forms settings section.
- Note: deploying the form handler needs your Cloudflare API token to also carry the `Account · Workers Scripts · Edit` permission, plus a free `workers.dev` subdomain on the account (claimed once from Workers & Pages). The rest of the plugin is unchanged and needs neither.

### 1.7.0
- New: **Translation-ready.** The admin UI, the Setup Guide, the contextual Help tabs, and the on-screen labels and descriptions are now wrapped in WordPress i18n functions against the `staticforge-for-cloudflare-pages` text domain, and a `languages/staticforge-for-cloudflare-pages.pot` template ships with the plugin. Translations can now be contributed at https://translate.wordpress.org/projects/wp-plugins/staticforge-for-cloudflare-pages/. Nothing changes for English installs.
- Fix: **More post links get rewritten to your Public Site URL.** The URL rewriter used to match only your site's exact home URL, so a link an editor had pasted as `http://` when the site is `https://`, or with a `www.` that the site doesn't use (or the other way round), or as a protocol-relative `//your-site/...`, was left pointing at the WordPress origin. Those near-miss spellings of your own host are now folded onto the canonical form first, so they rewrite along with everything else. Third-party links are untouched, and `/wp-content/` assets still follow the bundle / keep-on-origin rules as before.

### 1.6.0
- New: **Self-hosted fonts are bundled automatically.** A font whose `@font-face src` still points at your WordPress host is a cross-origin request once the page is served from `*.pages.dev`. Browsers fetch fonts in CORS mode, your origin doesn't send an `Access-Control-Allow-Origin` header, and the font gets blocked: the console fills with "blocked by CORS policy" errors and the page falls back to a system typeface. StaticForge now scans each rendered page for `.woff2 / .woff / .ttf / .otf / .eot` files served from your own host, ships them inside the deploy, and rewrites their URLs to your Public Site URL so they load same-origin. This covers theme webfonts, icon fonts, and Astra's local Google Fonts at `wp-content/astra-local-fonts/`. Third-party fonts (Google Fonts on `fonts.gstatic.com`, etc.) already send CORS headers and are left alone. On by default; new setting `bundle_fonts`. Ignored when "Rewrite `/wp-content/` URLs" is on, since that already rewrites fonts. Run one Full Rebuild after updating so every page picks it up.
- Improved: **Extra paths to include** now accepts a path relative to `wp-content/`. If an entry isn't found at the WordPress root, the plugin looks under `wp-content/` before giving up, so `astra-local-fonts` resolves the same as `wp-content/astra-local-fonts`, and both the copy and the URL rewrite act on the real files. This removes the most common reason a bundled asset kept pointing at the old domain: the rewrite hinges on the `wp-content/` prefix, and a bare path used to silently miss it.

### 1.5.0
- New: **Extra paths to include** (Export Scope settings). List files or folders, one path per line relative to your WordPress root, and the plugin copies them straight off local disk into the Cloudflare Pages deploy. It's for assets the crawler never sees in the rendered HTML: a plugin's icon font (Elementor's Font Awesome at `wp-content/plugins/elementor/assets/lib/font-awesome`, for example), a webfont folder, a downloadable PDF. Whole folders are pulled in recursively, a single file is taken as-is, and a trailing wildcard (`wp-content/uploads/2025/*.pdf`) is expanded. Bundled files under `/wp-content/` get their URLs pointed at the live host so the deployed page loads the bundled copy, while everything else under `/wp-content/` stays on origin as before. Because the files are read locally, there's no origin firewall in the way. Paths are confined to the WordPress root. Anything escaping it via `..` or a symlink is skipped and logged, and each rebuild is capped at 5,000 files / 200 MB. New setting `extra_paths`, new class `SFORGE_Extra_Assets`.

### 1.4.1
- Fix: corrected a phpcs suppression that named a sniff which does not exist (`directory_rmdir` instead of `file_system_operations_rmdir`), so the suppression silently did nothing and Plugin Check reported an error on the export mirror cleanup.
- Fix: annotated two read-only `$_GET` reads in the post-list Rebuild notice that Plugin Check flagged for nonce verification. The state change behind them was already nonce-verified; the notice only displays.
- Fix: shortened the 1.4.0 upgrade notice, which exceeded the 300-character limit.
- No functional change.

### 1.4.0
- New: **Partial rebuilds.** Publishing a post used to re-render the whole site. Each page costs one HTTP round-trip to the origin and they run sequentially, so a 1,400-page site paid 1,400 fetches to fix a typo. The plugin now re-renders only the pages an edit invalidates (the post, its term archives, its author archive, its post type archive, the homepage and posts page, plus their translations) and reuses the export cache for the rest.
- New: **The export directory is now the deploy source.** Rendered pages were always written to `wp-content/uploads/sforge-export/`, but the deploy was built from an in-memory copy and that directory was never read back. It is now the source of truth for the manifest, which is what makes partial rebuilds possible: a Cloudflare Pages deployment is a whole-site snapshot, so the manifest must list every file even when only a few changed.
- Improved: **Memory no longer scales with site size.** Files are streamed from disk for hashing and read back only for assets Cloudflare reports as new, so peak memory tracks the 25 MB upload batch rather than the whole site. Helps rebuilds that stalled at the Manifest step on memory-limited hosts.
- New: **Stale pages are pruned.** Deleting or unpublishing a post removes its exported HTML so it stops being served. Pruning is scoped to HTML and refuses to run when a partial rebuild's URL list looks implausibly short, logging a warning instead of deleting most of the live site.
- New: **Two rebuild buttons.** "Rebuild Changed + Deploy" renders only what changed; "Full Rebuild + Deploy" re-renders everything and reconciles the export cache. Auto-deploy uses the partial path.
- New: **Per-post Rebuild action** on post and page list tables, for pushing one page live without waiting out the debounce.
- Improved: bundled uploads already in the export cache are no longer re-fetched from the origin on every rebuild.
- Improved: a failed render now keeps the previously exported page instead of dropping it from the deploy.
- Internals: new `SFORGE_Export_Store`, `SFORGE_Rebuild`, `SFORGE_Post_Actions`; new `SFORGE_Deployer::deploy_dir()` / `hash_file()`; new `sforge_partial_rebuild` cron hook. Asset hashing is unchanged, so assets already cached at Cloudflare stay cached.

### 1.3.1
- Fix: removed a UTF-8 byte order mark (BOM) that was saved into the main plugin file during the 1.3.0 release. Those three bytes sit before the opening `<?php` tag, so PHP emitted them as output on every request. Two visible symptoms: WordPress reported "The plugin generated 3 characters of unexpected output during activation" on the Plugins screen, and Site Health failed with "The REST API did not process the `context` query parameter correctly" because the stray bytes were prepended to every REST response and broke JSON parsing. Anyone on 1.3.0 should update. No functional change otherwise; 1.3.0's render origin override is untouched.

### 1.3.0
- New: **Render origin override** (Performance settings). The export renders each page by fetching it over HTTP from the site's own URL, one request at a time. When the domain runs behind a CDN/proxy (e.g. Cloudflare), every one of those requests leaves the server and comes back through the edge. On a site with hundreds or thousands of pages (large multilingual sites especially) that round-trip dominates the rebuild time. Set this field to a host that reaches WordPress directly on the same box (usually `http://127.0.0.1`, or `http://127.0.0.1:8080` if PHP listens on another port) and the whole crawl stays local. The plugin keeps your real domain in the `Host` header so WordPress still serves the correct site/language variant, and TLS verification is skipped for the override only (a loopback certificate won't match the public host). Applies uniformly to page renders, inlined CSS fetches, mirrored sitemaps, and bundled uploads; only URLs on the origin host are redirected, everything else is fetched unchanged. Leave blank to keep the previous behaviour. New setting `render_origin`, new helper `SFORGE_Renderer::localize_request()`.

### 1.2.1
- Docs: added a troubleshooting/FAQ entry for the most common DNS-cutover mistake: leaving WordPress's own **WP Address** (`siteurl`) / **Site Address** (`home`) on the public host after the apex is pointed at Cloudflare Pages. WordPress then builds the login URL against the static site (`https://example.com/wp-login.php?redirect_to=https://dashboard.example.com/...`), so you can't log in or trigger a redeploy. Fix documented in the README, the in-plugin Setup Guide, and this FAQ: pin `WP_HOME` + `WP_SITEURL` to the dashboard host in `wp-config.php` while keeping the plugin's **Public Site URL** on the public host.
- Docs: comprehensive troubleshooting on every surface. Reorganised Troubleshooting into grouped sections (Login & DNS cutover, Setup & connection, Rebuild won't start or finish, Deploy step errors, Live site looks wrong, Sitemaps & multilingual, Limits & frequency), 26 entries keyed to the exact Activity Log messages, including the WP-Cron case where a queued rebuild never starts. The same coverage now lives in all three places: this readme/FAQ, the GitHub README, and the in-plugin Setup Guide.
- Documentation only, no functional code change.

### 1.2.0
- New: **TranslatePress multilingual export.** The plugin now auto-detects an active TranslatePress install and expands the export URL list with every secondary-language URL, using TranslatePress's own URL converter so the configured permalink mode is honoured. Each language is rendered to static HTML and shipped in the deploy. Translations are stored in the WordPress database but rendered server-side, so the frozen HTML is already fully translated, with no runtime database dependency on the live site. Supports TranslatePress **subdirectory** mode (`/fr/`, `/de/`); secondary-language URLs on a different host (TranslatePress **subdomain / separate-domain** mode) are skipped, since a single Cloudflare Pages project serves one hostname, and a notice is written to the activity log. Auto-on when TranslatePress is detected; opt out with `add_filter( 'sforge_translatepress_export', '__return_false' )`. New class `SFORGE_TranslatePress`, new filter `sforge_translatepress_export`.

### 1.1.1
- Fix: removed the plugin's own injected "View details" row-meta link to prevent a duplicate entry, since WordPress now auto-injects "View details" for wp.org-hosted plugins. Row meta is now `View details | Plugin Support | Contact Developer`.

### 1.1.0
- New: **Bundle `/wp-content/uploads/` into deploy** setting. When ticked, the plugin scans every rendered page for uploads URLs (`<img src>`, `srcset`, `og:image`, JSON-LD `image`/`logo`/`thumbnailUrl`, inline CSS `url()`, oEmbed thumbnails), fetches each file from the origin during rebuild, and ships them inside the Cloudflare Pages deploy at their original paths. Designed for shared-hosting origins (HostArmada, SiteGround, etc.) whose firewall blocks Cloudflare Worker / proxy IPs, making the standard `/wp-content/*` proxy approach return 520/522. Theme/plugin assets still load from origin; uploads cost scales with files actually referenced (CF dedupes unchanged hashes between deploys).
- Fix: `*.pages.dev` 301 redirect is now a client-side JS snippet injected into every page rather than a `functions/_middleware.js` Pages Function. The Direct Upload API does not compile a `functions/` directory or activate `_worker.js` advanced mode (those files are stored as static assets and never execute), so the previous server-side approach silently did nothing. The new JS redirect runs synchronously before any paint, preserves `path + query + hash`, and works on every deploy regardless of upload method. Canonical / og:url / JSON-LD continue to point at the live host so SEO consolidation remains correct.
- Plugin renamed from "Send Static to Pages" to "StaticForge for Cloudflare Pages". Folder slug, main file, text domain, all class/constant/function/option prefixes (`SSTP_`/`sstp_` → `SFORGE_`/`sforge_`), and the `sstp_full_rebuild` cron hook moved over together.
- One-time migration on `plugins_loaded` (priority 1): legacy `sstp_settings`, `sstp_log`, and any pending `sstp_full_rebuild` cron event are copied/rescheduled to the new keys/hook so existing installs upgrade without losing configuration. Guarded by a `sforge_migrated_from_sstp` flag.
- `uninstall.php` now also removes legacy `sstp_*` keys and clears the `sstp_full_rebuild` cron hook.
- WordPress 7.0 tested and audited, no deprecated API usage; admin-only integration so the iframed editor in WP 7.0 has no functional impact.
- WordPress 7.0 Connectors API integration: registers a `deployment_target` connector (`sforge-cloudflare-pages`) on the `wp_connectors_init` action so the plugin appears on the central Connections screen and links back to the StaticForge settings page for credential management. Falls back silently on WP < 7.0.
- Added plugin action links: `Settings` and `Support on Ko-fi` next to Deactivate.
- Added plugin row meta: `Plugin Support` (WordPress.org forum) and `Contact Developer`.
- Donate link moved to Ko-fi (https://ko-fi.com/gunjanjaswal).

### 1.0.1
- New: social-aware dashboard noindex: robots.txt now explicitly allows `/wp-content/uploads/` for facebookexternalhit / facebookcatalog / Twitterbot / LinkedInBot / Pinterestbot / WhatsApp / Slackbot / Discordbot / TelegramBot / Applebot / redditbot / Tumblr / iframely / Embedly / Mastodon / Bluesky / meta-externalagent. The `X-Robots-Tag` HTTP header is also skipped for media paths and social-scraper user agents so og:image previews resolve correctly when posts are shared.
- New: `*.pages.dev` 301-redirect middleware: when the configured Public Site URL is a custom domain, the plugin emits `functions/_middleware.js` into the deploy that intercepts requests to `<project>.pages.dev` and permanently redirects them to the canonical live host. Auto-skipped when Public Site URL is itself a `.pages.dev` URL.
- New: opt-in **Rewrite `/wp-content/` URLs** setting plus a "Clean /wp-content/ URLs (advanced)" section in the in-plugin Setup Guide and README covering Cloudflare Worker and Nginx/Apache reverse-proxy setups for fully clean live URLs (og:image, JSON-LD image/logo, srcset).
- New: standalone Person + ProfilePage JSON-LD module for author archives (emits even when an SEO plugin is active, with distinct `@id` suffix). sameAs auto-collected from user_url + user_meta for Twitter/X, Facebook, LinkedIn, Instagram, YouTube, GitHub, Pinterest, TikTok, Threads, Medium, Mastodon, Bluesky. Optional `jobTitle` / `worksFor` from custom meta.
- New: dashboard auto-noindex on activation: physical `Disallow: /` robots.txt at webroot (existing file backed up to `robots.txt.sforge-backup`), `wp_robots` filter, `X-Robots-Tag` HTTP header, `robots_txt` filter. Plugin's own export fetches are exempt via `X-SFORGE-Export` header. Restored on deactivation.
- New: fallback sitemap.xml: when origin has no sitemap, plugin builds a standards-compliant `<urlset>` from native WP data (homepage + selected post types + taxonomy term archives + author archives).
- New: granular sitemap generator settings: per-post-type checkboxes, include/exclude homepage / taxonomies / authors, and a split-mode toggle that emits a `<sitemapindex>` referencing per-type sub-sitemaps. Filter: `sforge_sitemap_groups`.
- New: featured image LCP boost: auto-adds `fetchpriority="high"`, `loading="eager"`, `decoding="async"` on the post's featured image. Works on any theme using `the_post_thumbnail()` / `get_the_post_thumbnail()`.
- New: activity-log visibility for sitemap decisions: distinguishes "mirrored from origin" vs "generated locally (single|split mode)" vs explicit warnings when fallback yields no groups.
- New: auto-backfill new option defaults on `plugins_loaded` so existing installs pick up new settings without a deactivate/reactivate.
- Improved: URL rewriter now also handles escaped forward slashes (`https:\/\/origin\/...`) so JSON-LD, REST embeds, and inline JSON payloads get rewritten to the public host. `/wp-content/` skip preserved in both literal and escaped forms.
- Improved: mirrored sitemaps now strip `<?xml-stylesheet ... ?>` directives and rewrite protocol-relative `//host` references so the dashboard host doesn't leak into the public sitemap.
- Improved: `Sitemap:` line in custom robots.txt is auto-managed: any user-typed directive is stripped and replaced with the actual deployed sitemap path (sitemap.xml / sitemap_index.xml / wp-sitemap.xml / etc.) so the URL is never broken.
- Improved: settings page redesign: colour-coded section cards, hero header, status pill, live activity log, "Setup Guide" link.
- Improved: filemtime-based cache busting on plugin admin CSS/JS so settings UI updates show immediately.
- Improved: deploy log now reports per-batch upload progress (count + size + duration + cumulative total).
- Improved: bumped PHP memory limit to 512 MB during full rebuild.
- Improved: multipart/form-data deployment POST (was URL-encoded, which Cloudflare rejected as "Request body is incorrect").
- Improved: Dashicons explicitly enqueued as a stylesheet dependency on plugin admin pages.
- Improved: "Rebuild + Deploy Now" / "Test Connection" / "Clear Log" now scroll to and briefly highlight the Activity Log section.
- Fix: fatal parse error caused by `?>` inside a `//` line comment terminating the `<?php` block. Replaced with block comment.
- Fix: CDATA-wrapped `<loc>` entries in sitemap-index files now expand correctly to child sitemap URLs.

### 1.0.0
- Initial public release.
- Cloudflare Pages Direct Upload API client (multipart/form-data deployment).
- Whole-site crawl: posts, pages, custom post types, taxonomy and author archives, homepage.
- CSS inlining for self-contained pages.
- Featured image LCP boost: `fetchpriority="high"`, `loading="eager"`, `decoding="async"`.
- Built-in SEO metadata injection: meta description, robots, canonical, Open Graph, Twitter Card.
- JSON-LD schemas: WebSite + SearchAction, Organization, Article, WebPage, Person + ProfilePage on author archives, CollectionPage on taxonomy archives, BreadcrumbList, auto-detected FAQPage and HowTo.
- Two-tier dedup: auto-pause all injection on general SEO plugins (Yoast, Rank Math, AIO SEO, SEOPress, The SEO Framework, Slim SEO, Squirrly, SmartCrawl, WP Meta SEO); pause only JSON-LD on schema-only plugins (saswp, Schema Pro, WPSSO, Schema by Hesham, Schema App, Magazine3 Schema variants).
- Sitemap mirroring with CDATA-wrapped `<loc>` support, `<?xml-stylesheet ?>` strip, and protocol-relative URL rewriting.
- Fallback sitemap.xml auto-generated from the crawled URL list when origin exposes none.
- Granular sitemap generator settings: per-post-type, homepage, taxonomies, authors, single vs split (sitemapindex + per-type sub-sitemaps).
- Editable robots.txt for the live site with auto-managed `Sitemap:` directive matching the actually-deployed sitemap path.
- Auto-backfill of new option keys on plugin update so existing installs pick up new defaults without deactivate/reactivate.
- Dashboard auto-noindex on activation (physical robots.txt + filters + X-Robots-Tag header), restored on deactivation.
- Defensive noindex stripping on export.
- Auto-deploy on publish/update with configurable debounce.
- Live activity log with auto-refresh and status indicator.
- Built-in Setup Guide page and WordPress contextual Help tabs.


## 🤝 Contributing

Issues & PRs welcome. Contact: [hello@gunjanjaswal.me](mailto:hello@gunjanjaswal.me)

---

## ☕ Support

If StaticForge saves you time or money, consider supporting the development on Ko-fi:

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/gunjanjaswal)

---

## 📄 License

GPL-2.0-or-later. Same as WordPress.

---

## 👤 Author

**Gunjan Jaswal**

- Website: [gunjanjaswal.me](https://gunjanjaswal.me)
- Email: [hello@gunjanjaswal.me](mailto:hello@gunjanjaswal.me)
- Ko-fi: [ko-fi.com/gunjanjaswal](https://ko-fi.com/gunjanjaswal)
- GitHub: [@gunjanjaswal](https://github.com/gunjanjaswal)
- WordPress.org: [staticforge-for-cloudflare-pages](https://wordpress.org/plugins/staticforge-for-cloudflare-pages/)
