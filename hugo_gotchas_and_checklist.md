# Hugo Gotchas & Solutions

Common Hugo errors and warnings encountered during site development, with solutions. Useful for generating new Hugo sites.

---

## 1. Deprecated `paginate` Config (Hugo v0.128.0+)

**Error:**
```
ERROR deprecated: site config key paginate was deprecated in Hugo v0.128.0 
and subsequently removed. Use pagination.pagerSize instead.
```

**Cause:** Hugo removed the old `paginate` top-level config key.

**Solution:** Use the new TOML section syntax:

```toml
# ❌ Old (doesn't work)
paginate = 12

# ✅ New (correct)
[pagination]
pagerSize = 12
```

---

## 2. Empty Theme String Module Error

**Error:**
```
Error: command error: failed to load modules: module "" not found in "/path/to/themes"; 
either add it as a Hugo Module or store it in "/path/to/themes": module does not exist
```

**Cause:** Setting `theme = ""` tells Hugo to load an empty/nonexistent theme as a module.

**Solution:** Remove the `theme` line entirely from `config.toml`:

```toml
# ❌ Don't do this
theme = ""

# ✅ Remove it completely
# (Hugo will use layouts/ directory directly)
```

**When to use:**
- Use `theme = "theme-name"` when using an external theme
- Omit it entirely when building a custom theme from scratch

---

## 3. Raw HTML Omitted in Markdown

**Warning:**
```
WARN  Raw HTML omitted while rendering "/path/to/file.md"; 
see https://gohugo.io/getting-started/configuration-markup/#rendererunsafe
```

**Cause:** Hugo's Goldmark markdown renderer blocks raw HTML by default for security.

**Solution:** Enable unsafe HTML rendering in `config.toml`:

```toml
[markup.goldmark.renderer]
unsafe = true
```

**When to use:**
- Building pages with inline `<style>` blocks (e.g., color scheme previews)
- Custom HTML layouts within markdown
- Color swatches, complex styling in markdown

**Warning:** Only enable if you trust your content sources. Don't enable if users submit markdown.

---

## 4. Suppress Raw HTML Warning

**Warning:**
```
WARN  found no layout file for "json" for kind "home": 
You should create a template file which matches Hugo Layouts Lookup Rules...
```

**Cause:** Hugo generates warnings for raw HTML, even when enabled.

**Solution:** Add to `config.toml`:

```toml
ignoreLogs = ["warning-goldmark-raw-html"]
```

**Suppresses:** Only the raw HTML warning (safe to use with unsafe HTML enabled).

---

## 5. JSON Output Layout Missing

**Warning:**
```
WARN  found no layout file for "json" for kind "home": 
You should create a template file which matches Hugo Layouts Lookup Rules for this combination.
```

**Cause:** `[outputs] home = ["HTML", "JSON"]` requests JSON output but no template exists.

**Solution (Option A):** Remove JSON output:

```toml
[outputs]
  home = ["HTML"]  # Remove "JSON"
```

**Solution (Option B):** Create a JSON layout:

```toml
# layouts/index.json
{{ range .Site.RegularPages }}
{{ .Title }}
{{ end }}
```

**When to use Option A:**
- Simple sites, no API needed
- Pinterest-style content sites
- Blogs without JSON feeds

**When to use Option B:**
- Exposing content as JSON API
- Building search indexes (Lunr.js)
- Headless CMS scenarios

---

## 6. Type Filter in List Templates

**Issue:** Non-content pages (about, contact, privacy) appearing in article grid.

**Solution:** Filter by content type:

```hugo
{{ range .Paginator.Pages }}
  {{ if eq .Type "articles" }}
    {{ partial "card.html" . }}
  {{ end }}
{{ end }}
```

**Setup:**
1. Create `content/articles/` directory
2. Place content articles there (auto-type: "articles")
3. Place non-content pages in `content/` root (auto-type: matches folder)

**Directory structure:**
```
content/
├── _index.md          # type: ""
├── about.md           # type: ""
├── contact.md         # type: ""
├── privacy.md         # type: ""
└── articles/
    ├── _index.md      # type: "articles"
    └── article.md     # type: "articles"
```

---

## 7. Header/Hamburger Menu on Mobile

**Issue:** Navigation doesn't collapse on mobile devices.

**Solution:** Use CSS checkbox hack (no JS required):

```html
<!-- header.html -->
<input type="checkbox" id="nav-toggle" class="nav-toggle">
<label for="nav-toggle" class="nav-toggle-label">☰</label>
<nav>
  <!-- menu items -->
</nav>
```

```css
/* CSS in baseof.html -->
.nav-toggle { display: none; }
.nav-toggle-label { display: none; }

@media (max-width: 480px) {
  .nav-toggle-label { display: block; }
  .nav-toggle:checked ~ nav { max-height: 300px; }
}
```

**Advantages:**
- Works without JavaScript
- Minimal CSS (checkbox hack)
- Smooth toggle animation

---

## 8. Color Contrast Accessibility

**Issue:** Colors don't meet WCAG AA (4.5:1) contrast ratio.

**Solution:** Test colors before using:

```bash
# Command-line tool
npm install -g wcag-contrast
wcag-contrast "#8B4513" "#F5EBE0"  # outputs: 6.03:1 ✓ PASS
```

**Online tools:**
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Polypane Contrast Checker](https://www.polypane.app/)

**Common mistakes:**
- Light text on light background (fails)
- Dark gray on black (fails)
- Light accent colors on white (fails)

**Test these:**
- Primary color on background
- White text on primary color
- Secondary colors on backgrounds
- Links on all backgrounds

---

## 9. CSS Variables in Hugo Templates

**Issue:** Need to inject config values into CSS dynamically.

**Solution:** Use Hugo template syntax in `<style>` tags:

```html
<style>
  :root {
    --primary: {{ .Site.Params.colors.primary }};
    --accent: {{ .Site.Params.colors.accent }};
  }
  
  button {
    background: var(--primary);
  }
</style>
```

**Requirements:**
- Must be in `.html` layout file (not separate CSS)
- Requires `unsafe = true` in markup config if in markdown
- Use `{{ .Site.Params.fieldName }}` to access config values

**Example config.toml:**
```toml
[params.colors]
  primary = "#8B4513"
  accent = "#D4A574"
```

**Access in template:**
```html
{{ .Site.Params.colors.primary }}  <!-- outputs: #8B4513 -->
```

---

## 10. Infinite Scroll Implementation

**Issue:** Pagination doesn't load more posts as user scrolls.

**Solution:** Use Intersection Observer API:

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting && !isLoading) {
      loadMoreArticles();
    }
  });
});

const sentinel = document.getElementById('infinite-scroll-sentinel');
if (sentinel) {
  observer.observe(sentinel);
}
```

**HTML setup:**
```html
<div id="articles-container" class="articles-grid">
  <!-- articles loaded here -->
</div>

<!-- Sentinel element triggers load -->
<div id="infinite-scroll-sentinel"></div>
```

**Note:** This is a basic implementation. Production sites may need:
- Loading state management
- Error handling
- Fallback pagination if JS disabled
- CDN-hosted polyfills for older browsers

---

## 11. Sticky Header with z-index

**Issue:** Header hidden behind content when scrolling.

**Solution:** Use sticky positioning with high z-index:

```css
header {
  position: sticky;
  top: 0;
  z-index: 100;
  background-color: white;
  border-bottom: 1px solid var(--border);
}
```

**Why it matters:**
- Keeps navigation visible while scrolling
- Doesn't use `fixed` (saves mobile real estate)
- z-index: 100 ensures it's above content

---

## 12. Image Lazy Loading

**Issue:** All images load immediately, slowing page speed.

**Solution:** Add `loading="lazy"` attribute:

```html
<!-- In card.html or article pages -->
<img src="{{ .Params.image }}" 
     alt="{{ .Title }}" 
     loading="lazy"
     width="280"
     height="350">
```

**Browser support:**
- Chrome 76+
- Firefox 75+
- Safari 15.1+
- Edge 79+

**Graceful degradation:** Browsers without support load normally (no errors).

---

## 13. Semantic HTML & Accessibility

**Common issues:**
- Missing `<main>` tag (wraps page content)
- No `<nav role="navigation">` (navigation landmark)
- Missing `<article>` tags (content structure)
- No `aria-label` on interactive elements

**Solution:**

```html
<!-- baseof.html -->
<header>
  <nav role="navigation" aria-label="Main navigation">
    <!-- nav items -->
  </nav>
</header>

<main class="container">
  <!-- page content -->
</main>

<footer role="contentinfo">
  <!-- footer content -->
</footer>
```

**Accessibility checklist:**
- [ ] `<h1>` once per page
- [ ] Logical heading hierarchy (h1 > h2 > h3)
- [ ] `<main>` wraps content
- [ ] `<nav>` with `role="navigation"`
- [ ] `<footer>` for site footer
- [ ] `<article>` for content
- [ ] All images have alt text
- [ ] Links have visible focus states

---

## 14. Responsive Images & Picture Element

**Issue:** Large images slow down mobile users.

**Solution (simple):** Max-width CSS:

```css
img {
  max-width: 100%;
  height: auto;
}
```

**Solution (advanced):** Use picture element:

```html
<picture>
  <source srcset="image-small.webp" media="(max-width: 480px)" type="image/webp">
  <source srcset="image-large.webp" type="image/webp">
  <img src="image-large.jpg" alt="Description">
</picture>
```

**For Hugo:** Use built-in image processing:

```hugo
{{ $image := resources.Get "images/photo.jpg" }}
{{ $small := $image.Resize "480x" }}
{{ $large := $image.Resize "1200x" }}

<img src="{{ $large.RelPermalink }}" alt="Photo" loading="lazy">
```

---

## 15. Mobile-First Breakpoints

**Standard breakpoints:**
```css
/* Mobile-first: base styles apply to all */
body { font-size: 14px; }

/* Tablet and up */
@media (min-width: 481px) {
  body { font-size: 16px; }
}

/* Desktop and up */
@media (min-width: 769px) {
  body { font-size: 18px; }
}
```

**Common mistakes:**
- Using `max-width` (desktop-first, outdated)
- Not testing at 375px (iPhone SE minimum)
- Forgetting hamburger menu at 480px

**Testing:**
```bash
# Chrome DevTools: Ctrl+Shift+M (Mac: Cmd+Shift+M)
# Or manually resize browser window
```

---

## 16. Hugo Server vs. Production Build

**Development:**
```bash
hugo server
# Runs on localhost:1313
# Hot reload on file changes
# Includes draft posts
```

**Production:**
```bash
hugo
# Generates public/ folder
# Excludes drafts
# Optimized output
# No hot reload
```

**Troubleshooting:**
- Post not showing? Check `draft: false` in frontmatter
- Changes not visible? Kill server, run again
- Build fails locally? May work in production (check logs)

---

## 17. Config Frontmatter vs. Site Config

**Frontmatter (per-page):**
```yaml
---
title: "Article Title"
date: 2025-01-15
draft: false
pinDescription: "Share text"
image: "images/hero.jpg"
---
```

**Site Config (global):**
```toml
[params]
  description = "Site description"
  author = "Author Name"
```

**Access in templates:**
```hugo
{{ .Title }}                    <!-- from frontmatter -->
{{ .Site.Params.author }}       <!-- from config.toml -->
{{ .Site.Params.colors.primary }} <!-- nested params -->
```

---

## Quick Checklist for New Hugo Sites

- [ ] Remove or set `theme` correctly
- [ ] Use `[pagination] pagerSize` not `paginate`
- [ ] Enable `unsafe = true` for HTML in markdown
- [ ] Set `[outputs] home = ["HTML"]` (remove JSON if not needed)
- [ ] Create `content/articles/` for content pages
- [ ] Filter list templates by type
- [ ] Test colors for 4.5:1 contrast
- [ ] Add mobile breakpoints (480px, 768px)
- [ ] Include hamburger menu toggle
- [ ] Add semantic HTML (`<main>`, `<nav>`, `<footer>`, `<article>`)
- [ ] Test on actual mobile device (not just DevTools)
- [ ] Add alt text to all images
- [ ] Lazy load images below fold
- [ ] Run `hugo` (production build) before deploying

---

## Useful Hugo Docs

- [Hugo Configuration](https://gohugo.io/getting-started/configuration/)
- [Markup Rendering](https://gohugo.io/getting-started/configuration-markup/)
- [Pagination](https://gohugo.io/templates/pagination/)
- [Image Processing](https://gohugo.io/content-management/image-processing/)
- [Taxonomies](https://gohugo.io/content-management/taxonomies/)
- [Outputs Formats](https://gohugo.io/templates/output-formats/)

---

**Last updated:** November 2025  
**Hugo version:** v0.128.0+
