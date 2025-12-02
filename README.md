# Design Decades - Hugo Template

A Pinterest-optimized Hugo template for vintage design inspiration content.

## Quick Start

```bash
# Install Hugo (if not already installed)
# https://gohugo.io/installation/

# Run local server
hugo server

# Build for production
hugo
```

Site runs on `localhost:1313` by default.

## Structure

```
├── config.toml           # Site config + color palette
├── content/              # All articles
│   ├── _index.md        # Homepage
│   └── articles/        # Article posts
├── layouts/             # Template files
│   ├── _default/
│   │   ├── baseof.html  # Base template
│   │   ├── list.html    # Homepage/listing
│   │   └── single.html  # Article detail
│   └── partials/
│       ├── header.html
│       ├── footer.html
│       ├── card.html    # Article card component
│       └── pinterest-meta.html
├── static/              # Images and assets
└── README.md
```

## Configuration

### Colors
Edit `config.toml` in the `[params.colors]` section:

```toml
[params.colors]
primary = "#8B4513"       # Main brand color
accent = "#D4A574"        # Highlights & CTAs
secondary = "#6B8E7F"     # Supporting color
background = "#F5EBE0"    # Page background
text = "#3E2723"          # Body text
lightText = "#8D7964"     # Secondary text
border = "#D7CCC8"        # Dividers & borders
```

### Pagination
```toml
[params.pagination]
infiniteScroll = true     # Enable/disable infinite scroll
itemsPerPage = 12         # Articles per page
```

## Article Frontmatter

```yaml
---
title: "Article Title"
date: 2025-01-15
description: "Meta description for search engines"
pinDescription: "80-100 character description for Pinterest"
image: "images/article-hero.jpg"  # Required for cards & Pinterest
tags:
  - vintage
  - design
---
```

## Images

- Store images in `static/images/`
- Recommended hero image: 1200px wide × 1500px tall (vertical)
- Card images: 280px × 350px (auto-cropped by template)
- Optimize for web (use WebP or compressed JPEG)

## Features

✓ Pinterest rich pins (metadata + structured data)
✓ Responsive design (mobile-first)
✓ Vintage warm color palette (configurable)
✓ Card-based article layout
✓ Infinite scroll pagination
✓ Social sharing (Pinterest, Instagram, etc.)
✓ WCAG AA accessible
✓ Semantic HTML

## Customization

### Add a Page (e.g., About)
1. Create `content/about.md`
2. Add frontmatter with title
3. Hugo auto-generates `/about/`

### Change Colors
Update any hex values in `[params.colors]` in `config.toml`. All styles will update automatically.

### Modify Navigation
Edit `[[menu.main]]` entries in `config.toml`:

```toml
[[menu.main]]
  name = "New Page"
  url = "/new-page/"
  weight = 4  # Order in menu
```

### Social Links
Update `[params.social]` in `config.toml`:

```toml
[params.social]
pinterest = "https://pinterest.com/yourprofile"
instagram = "https://instagram.com/yourprofile"
twitter = "https://twitter.com/yourprofile"
```

## Publishing

1. Build the site: `hugo`
2. Deploy the `public/` folder to your host
3. Add Pinterest verification code to `layouts/partials/pinterest-meta.html` if needed

## Tips

- Keep article descriptions under 160 characters for best SEO
- Pinterest descriptions should be 80-100 characters
- Use 1-2 vertical images per article section for Pinterest optimization
- Internal links boost SEO—link related articles
- Add tags to articles for better organization

## Support

For Hugo docs: https://gohugo.io/documentation/
