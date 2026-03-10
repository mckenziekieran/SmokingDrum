# Smoking Drum Caribbean - Project Context

**Last updated:** February 17, 2026

## Overview

Static HTML website for Smoking Drum Caribbean, an authentic Caribbean BBQ catering business (6 years in England, now expanding to Scotland). Single-page site with all CSS and JS inline in `index.html`. No frameworks, no build step, no dependencies.

**Contact email:** caribbeancatering@gmail.com
**WhatsApp:** +44 7933 503467
**Social handle:** @smokingdrumcaribbean (Instagram, Facebook, TikTok)

## File Map

```
index.html                  -- entire website (HTML + inline CSS + inline JS)
faq.html                    -- FAQ page with collapsible accordion questions
privacy.html                -- privacy policy page
memory/PROJECT.md           -- this file (project context for agents)
.cursor/rules/              -- cursor rules for agent onboarding
images/
  logo.png                  -- main logo (used in nav, hero, burger menu)
  background/
    tropicalview3.avif      -- hero slider + angled divider
    tropicalview4.avif      -- hero slider + jamaica-vibe-strip
    tropicalview1.jpg       -- NOT currently used in code
    tropicalview2.jpg       -- NOT currently used in code
  branding/
    logo-illustration.webp  -- brand illustration (not used in current code)
  events/  (6 .webp)        -- catering event photos (not yet placed on site)
  food/    (14 .webp)       -- food photography (used in gallery + decorative)
  reviews/ (4 .jpeg)        -- Google/Facebook review screenshots (not yet placed)
```

## Current Sections (top to bottom)

1. **Nav** -- logo + hamburger menu with full-screen wooden sign links
2. **Hero** -- 2-slide tropical image slider, logo, tagline, CTAs ("OUR SERVICES", "BOOK CATERING")
3. **About** -- brand story, 6-year history, England-to-Scotland expansion
4. **Angled Divider** -- tropicalview3 background with clip-path
5. **Gallery** -- food photo grid (4-column, first item spans 2x2)
6. **Jamaica Vibe Strip** -- tropicalview4 background with green/gold overlay
7. **Shop** -- 3 sauces (Hot Honey £8, Jerk Mayo £6, Pepper Sauce £6) + Sauce Trio Bundle (£18, full-width)
8. **Services** -- 3 cards: Private Catering, Local Catering, Corporate Catering
9. **Testimonials** -- horizontal scrolling review cards with auto-scroll
10. **Contact** -- email, phone (placeholder), social links + Formspree booking form
11. **Footer** -- brand name, social icons, email, FAQ/Privacy links, copyright, checker pattern

**Removed sections (do NOT re-add):** Food truck locator, wedding catering card, "Build Your Sauce" tool, wooden signpost mid-page nav.

## Design System

### Colors (CSS custom properties in `:root`)
- `--accent-green: #009B3A` (Jamaica flag green -- NOT #7CFC00)
- `--accent-yellow: #FFD700` (gold)
- `--black: #000000`
- `--charcoal: #0a0a0a`
- `--cream: #ffffff`
- `--cream-dim: rgba(255,255,255,0.7)`

### Fonts (Google Fonts)
- **Bebas Neue** (`--display`) -- headers, buttons, display text
- **Playfair Display** (`--accent`) -- section titles, italic accents
- **Outfit** (`--body`) -- body text
- **Permanent Marker** (`--handwritten`) -- wooden sign nav links

### Visual Patterns
- Palm leaf SVG corners on Hero, Gallery, Shop, Contact sections
- Wooden sign arrow-shaped nav links in burger menu (alternating colors)
  - **Updated (Feb 14, 2026):** Burger menu background now semi-transparent (rgba 0.85), buttons thinner vertically (0.8rem padding), hover animations amplify rotation + scale, twin vertical lines removed
- Caribbean checker pattern in footer
- Blur effects on tropical background images
- Green tint hero overlay

## Architecture

- **Everything is inline** in `index.html` -- CSS in `<style>`, JS in `<script>`. Do not create external CSS/JS files unless explicitly asked.
- **Google Fonts** loaded via `<link>` in `<head>`.
- **Contact form** uses Formspree (`action="https://formspree.io/f/PLACEHOLDER"` -- ID not yet set).
- **Hero slider** uses vanilla JS with 5-second interval.
- **Testimonials** auto-scroll with `setInterval`, pausing on hover/touch.
- **Scroll reveals** use IntersectionObserver-style scroll listener (`.reveal` class).
- **Responsive breakpoints:** mobile-first, key widths at 480px, 768px, 992px, 1200px.

## Outstanding Items

### Before Launch (required)
- [ ] Replace Formspree PLACEHOLDER with real form ID (line ~775, search "PLACEHOLDER")
- [x] Add phone number -- WhatsApp +44 7933 503467 integrated (contact section, floating button, footer, sub-pages)
- [ ] Add favicon files: `favicon-32x32.png`, `favicon-16x16.png`, `apple-touch-icon.png`

### After Launch (recommended)
- [ ] Replace sauce placeholder images with real product photos
- [ ] Place event photos from `images/events/` into the gallery or services section
- [ ] Place review screenshots from `images/reviews/` on the site
- [ ] Set up Google Analytics
- [ ] Verify all social media links point to correct profiles
