# Design Decades - Site Specifications

## Project Overview
A Hugo-based website for **decadedesign.com** showcasing vintage design inspiration from decades past. Optimized for Pinterest sharing with a simple, professional aesthetic inspired by designfordogs.com.

## Content & Purpose
- **Primary Content**: Vintage design inspiration from historical catalogs and archives
- **Format**: Individual articles with vertical pin-style layouts
- **Inspiration Source**: Existing vintage content, catalogs, historical references

## Site Structure

### Pages
- **Homepage** (`/`) — Listing of recent articles in card grid
- **Article Detail** (`/article-name/`) — Full article with Pinterest share integration
- **About** (`/about/`) — About page (planned)
- **Contact** (`/contact/`) — Contact page (planned)

### Navigation
- Top horizontal navigation (header)
- Simple header text logo ("Design Decades")
- Footer with business info, links, and social
- Responsive hamburger menu below 768px breakpoint

## Design Language

### Color Palette (Warm Earthy Retro)
All colors configurable in `config.toml`:
- **Primary**: #8B4513 (warm brown) — Main brand, headings
- **Accent**: #D4A574 (warm gold) — CTAs, highlights
- **Secondary**: #6B8E7F (sage green) — Supporting color
- **Background**: #F5EBE0 (cream) — Page background
- **Text**: #3E2723 (dark brown) — Body text
- **Light Text**: #8D7964 (muted brown) — Secondary text, meta
- **Border**: #D7CCC8 (light tan) — Dividers, borders

### Typography
- **H1**: 40px (desktop), 28px (mobile), bold, color: primary
- **H2**: 28px, bold
- **H3**: 20px, bold
- **Body**: 16px (desktop), 14px (mobile), 1.5-1.8 line-height
- **Max fonts**: 2-3 per site
- **Font stack**: System fonts (Apple/Google/Segoe)

### Spacing
- **Section gaps**: 40-60px desktop, 40px tablet, 24px mobile
- **Padding increments**: 8px, 16px, 24px, 32px
- **White space**: Substantial around CTAs and content blocks

## Layout

### Homepage/List Page
- **Grid layout**: Auto-fill responsive grid
- **Desktop**: 12-column with 280px card minimum
- **Tablet**: Adjusted column widths (250px minimum)
- **Mobile**: Single column, full width
- **Gap**: 32px (desktop), 24px (tablet), 20px (mobile)
- **Card height**: Variable (3-4 items visible above fold)

### Article Detail Page
- **Max width**: 800px centered
- **Hero image**: Full-width with margin bleed
- **Content line-height**: 1.8
- **Related articles**: 3 items at bottom in card grid

### Card Component
- **Image height**: 280px (portrait orientation)
- **Title**: 18px, primary color
- **Summary**: 14px, truncated to ~120 characters
- **Meta**: Date + Pinterest badge (if applicable)
- **Hover effect**: Subtle shadow + scale transform
- **Border**: 1px tan border, 4px corner radius

## Responsive Design

### Breakpoints
- **Mobile**: 375px-480px
- **Tablet**: 481px-768px
- **Desktop**: 769px+

### Mobile-First Approach
- Stack vertically by default
- Expand to grid at tablet breakpoint
- Optimize touch targets (44px minimum for buttons)
- Short paragraphs, frequent spacing
- Large readable image blocks

## Content Structure (Pinterest Optimized)

### Article Frontmatter
```yaml
title: "Article Title"
date: 2025-01-15
description: "Meta description (160 chars max)"
pinDescription: "Pinterest share text (80-100 chars)"
image: "images/hero.jpg"  # Required
tags:
  - vintage
  - design
  - category
```

### Article Layout
Per `pinterest_optimized_page_layout.md`:
- **Hook**: 3-5 punchy lines, no fluff
- **List structure**: 15-35 items, 1-3 lines each
- **Images**: One vertical image per section (1200px wide)
- **Micro-sections**: "Expert Tip", "Color Ideas", etc. every 4-6 items
- **Writing**: 10-15 words per sentence, highly skimmable
- **Bottom section**: "More Ideas/Variations" with 6-12 extra visuals
- **End**: "More Like This" with 3-5 internal links

### Image Specs
- **Hero**: 1200px wide × 1500px tall (vertical)
- **Card images**: 280px × 350px (auto-cropped)
- **Format**: WebP preferred, JPEG fallback
- **Optimization**: Compressed for web
- **Alt text**: Descriptive or empty if decorative
- **Lazy loading**: Below-fold images lazy load

## Features

### Pinterest Integration
✓ Rich pin metadata (title, description, image)
✓ Structured data (JSON-LD Article schema)
✓ "Save to Pinterest" button on articles
✓ `pinDescription` frontmatter field for custom share text
✓ Open Graph meta tags
✓ Pinterest verification code support

### Content & Navigation
✓ Article card grid with infinite scroll
✓ Infinite scroll configurable (on/off, items per page)
✓ Related articles sidebar/bottom section (3-5 items)
✓ Tags for article organization
✓ Breadcrumbs (planned for nested pages)

### Accessibility (WCAG AA)
✓ 4.5:1 text contrast minimum
✓ Semantic HTML (H1-H3, nav, main, article, footer)
✓ Keyboard navigation (logical tab order)
✓ Alt text on content images
✓ Visible focus indicators
✓ Skip links for keyboard users
✓ 44px minimum button height
✓ Single-column forms with visible labels

### Performance
✓ Responsive images (max-width: 100%, height: auto)
✓ Lazy loading for images below fold
✓ Optimized for web (WebP, compressed JPEG)
✓ No render-blocking resources
✓ Static site generation (Hugo) = fast

### Branding & Trust
✓ Professional, minimal aesthetic
✓ Consistent spacing & alignment
✓ Trustworthy typography hierarchy
✓ Clear CTAs with substantial white space
✓ Footer with business info + social links
✓ Contact CTA above and below fold

## Pagination & Infinite Scroll

### Configuration
```toml
[params.pagination]
infiniteScroll = true  # Enable/disable
itemsPerPage = 12      # Cards per page
```

### Behavior
- Initial load: 12 items (configurable)
- Scroll to bottom triggers load of next page
- Smooth append to DOM
- Intersection Observer for performance
- Fallback to traditional pagination if JS disabled

## Technical Stack
- **Generator**: Hugo (static site)
- **CSS**: Inline (no build tools required)
- **JavaScript**: Vanilla JS for infinite scroll
- **Schema**: JSON-LD for Rich Pins
- **Hosting**: Any static host (Netlify, Vercel, etc.)

## Future Enhancements
- [ ] About page
- [ ] Contact form
- [ ] Newsletter signup
- [ ] Search functionality
- [ ] Dark mode toggle
- [ ] Social sharing buttons (Twitter, Facebook)
- [ ] Reading time estimator
- [ ] Comment system (optional)
- [ ] Category archive pages
- [ ] Sitemap + RSS feed

## Customization Points
1. **Colors**: Edit `[params.colors]` in `config.toml`
2. **Navigation**: Edit `[[menu.main]]` in `config.toml`
3. **Social links**: Edit `[params.social]` in `config.toml`
4. **Pagination**: Adjust `itemsPerPage` and `infiniteScroll` toggle
5. **Contact email**: Update in `layouts/partials/footer.html`
6. **Articles**: Add new `.md` files in `content/`
7. **Images**: Store in `static/images/`, reference in article frontmatter

## Deployment
1. Run `hugo` to build `public/` folder
2. Deploy `public/` to static hosting
3. Configure domain in `config.toml` (`baseURL`)
4. Add Pinterest verification code to `layouts/partials/pinterest-meta.html`
5. Test on desktop, tablet, mobile (375px minimum)

## Content Guidelines
- **Article descriptions**: Under 160 characters
- **Pinterest descriptions**: 80-100 characters
- **Images per article**: 1-2 vertical images per section
- **Internal links**: Use for related content clustering
- **Tags**: 2-4 per article for organization
- **Update frequency**: Regular cadence for SEO boost
