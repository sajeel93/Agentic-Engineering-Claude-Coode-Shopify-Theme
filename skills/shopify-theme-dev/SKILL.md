---
name: shopify-theme-dev
description: Expert Shopify Online Store 2.0 theme development skill. Use whenever the user mentions Shopify themes, Liquid templates, sections, snippets, metafields, metaobjects, JSON templates, Dawn, OS 2.0, Shopify CLI, theme customization, storefront performance, Core Web Vitals, WCAG compliance, app integrations, structured data for products, Shopify SEO, collection/product/homepage template builds, or Claude Code context engineering for Shopify projects.
---

# Shopify Theme Developer Skill

A complete skill for building, customizing, and optimizing Shopify Online Store 2.0 themes
using best practices for performance, SEO, accessibility, and maintainability.

---

## Skill Overview

This skill covers:

- OS 2.0 architecture (JSON templates, sections everywhere, metafields)
- Liquid templating patterns
- Performance optimization (Core Web Vitals)
- SEO implementation (structured data, metadata, canonical tags)
- WCAG 2.1 AA accessibility compliance
- App integration patterns (minimal JS footprint)
- Claude Code context engineering for Shopify projects
- QA, launch, and monitoring checklists

For deep reference on specific topics, see:

- `references/liquid-patterns.md` — Liquid snippets, filters, and OS 2.0 patterns
- `references/performance.md` — Core Web Vitals, image optimization, script audit
- `references/seo.md` — Structured data, metadata, canonical, hreflang
- `references/app-integrations.md` — Judge.me, Smile.io, Omnisend, async loading
- `references/wcag.md` — Contrast, keyboard nav, ARIA, focus management

---

## Core Rules (Apply to Every Task)

1. **Mobile-first always** — design and test at 375px before desktop
2. **One H1 per template** — never duplicate, never omit
3. **No hardcoded content in Liquid** — all content via theme editor schema or metafields
4. **No render-blocking JS above fold** — defer or async all non-critical scripts
5. **Images: WebP + fallback, lazy-loaded, < 200kb for hero**
6. **WCAG AA minimum** — contrast ratio ≥ 4.5:1, keyboard navigable
7. **Preserve all URLs** — 301 redirect any change, zero redirect chains
8. **JSON templates only** — no `.liquid` templates for OS 2.0 pages
9. **Schema blocks for every section** — all content editable via admin
10. **Structured data validated** — Product, BreadcrumbList, Article schemas

---

## Project Setup

### Folder Structure

```
shopify-project/
├── CLAUDE.md                  ← Claude Code master context
├── PRD.md                     ← Product requirements
├── context/
│   ├── brand.md               ← Colors, fonts, tone of voice
│   ├── urls.md                ← URL map for SEO preservation
│   ├── seo-audit.md           ← SEO findings
│   └── app-stack.md           ← App configs and embed IDs
├── shopify/
│   ├── templates/             ← JSON templates
│   ├── sections/              ← Section Liquid files
│   ├── snippets/              ← Reusable partials
│   ├── assets/                ← CSS, JS, images
│   ├── layout/
│   │   └── theme.liquid       ← Global layout
│   └── config/
│       └── settings_schema.json
└── docs/
    ├── qa-checklist.md
    └── launch-checklist.md
```

### CLAUDE.md Template

Every Shopify project in Claude Code must have this file:

```markdown
# CLAUDE.md

## Project

[Store name] — Shopify OS 2.0 theme [build/redesign]
Full requirements: ./PRD.md | Brand context: ./context/brand.md

## Platform

- Shopify Online Store 2.0
- Theme: [Theme name]
- Shopify CLI version: [version]

## Absolute Rules

1. Mobile-first. 375px first, always.
2. One H1 per page — no exceptions.
3. No hardcoded content in Liquid files.
4. No render-blocking JS above fold.
5. All images: WebP + fallback, lazy-loaded.
6. WCAG AA: contrast ≥ 4.5:1 everywhere.
7. Preserve all existing URLs — 301 any change.
8. JSON templates only (no .liquid page templates).
9. Every section must have a schema block.
10. Validate all structured data before launch.

## Brand Colors

- Primary: [hex]
- Secondary: [hex]
- Text on Primary: [hex]
- Background: [hex]

## Active Apps

- [App name]: [embed ID / script handle]

## Definition of Done (Per Section)

- [ ] Lighthouse mobile score checked
- [ ] No console errors
- [ ] Schema block tested in theme editor
- [ ] Tested iOS Safari + Android Chrome
- [ ] Acceptance criteria in PRD confirmed
```

---

## OS 2.0 Architecture

### JSON Template Structure

Every page type must use a JSON template, not a `.liquid` template.

```json
// templates/index.json
{
  "sections": {
    "hero": {
      "type": "homepage-hero",
      "settings": {}
    },
    "trust-bar": {
      "type": "trust-bar",
      "settings": {}
    },
    "featured-collections": {
      "type": "collection-grid",
      "settings": {}
    },
    "reviews": {
      "type": "homepage-reviews",
      "settings": {}
    },
    "newsletter": {
      "type": "newsletter-block",
      "settings": {}
    }
  },
  "order": [
    "hero",
    "trust-bar",
    "featured-collections",
    "reviews",
    "newsletter"
  ]
}
```

### Required JSON Templates

| Template File                 | Page Type        |
| ----------------------------- | ---------------- |
| `templates/index.json`        | Homepage         |
| `templates/collection.json`   | Collection pages |
| `templates/product.json`      | Product pages    |
| `templates/page.about.json`   | About Us         |
| `templates/page.faq.json`     | FAQ page         |
| `templates/page.contact.json` | Contact page     |
| `templates/article.json`      | Blog posts       |
| `templates/blog.json`         | Blog index       |
| `templates/cart.json`         | Cart page        |
| `templates/search.json`       | Search results   |

---

## Section Architecture

### Section File Template

Every section must follow this pattern:

```liquid
{%- comment -%}
  Section: [section-name]
  Description: [what it does]
  Requires: [any dependencies]
{%- endcomment -%}

<section
  class="section-[name]"
  id="section-{{ section.id }}"
  aria-label="{{ section.settings.heading | escape }}"
>
  <div class="container">
    {%- if section.settings.heading != blank -%}
      <h2 class="section-heading">{{ section.settings.heading | escape }}</h2>
    {%- endif -%}

    {%- comment -%} Section content here {%- endcomment -%}
  </div>
</section>

{% schema %}
{
  "name": "[Section Display Name]",
  "tag": "section",
  "class": "section",
  "settings": [
    {
      "type": "text",
      "id": "heading",
      "label": "Heading",
      "default": "Default Heading"
    }
  ],
  "presets": [
    {
      "name": "[Section Display Name]"
    }
  ]
}
{% endschema %}
```

### Homepage Hero Section

```liquid
{%- assign hero_image = section.settings.image -%}

<section
  class="hero"
  id="section-{{ section.id }}"
  style="--hero-height: {{ section.settings.height }}vh;"
>
  <div class="hero__media">
    {%- if hero_image != blank -%}
      {{
        hero_image
        | image_url: width: 1920
        | image_tag:
          loading: 'eager',
          fetchpriority: 'high',
          widths: '375, 750, 1100, 1500, 1920',
          sizes: '100vw',
          class: 'hero__image'
      }}
    {%- endif -%}
  </div>

  <div class="hero__content">
    {%- if section.settings.heading != blank -%}
      <h1 class="hero__heading">{{ section.settings.heading | escape }}</h1>
    {%- endif -%}

    {%- if section.settings.subheading != blank -%}
      <p class="hero__subheading">{{ section.settings.subheading | escape }}</p>
    {%- endif -%}

    {%- if section.settings.button_label != blank -%}
      <a
        href="{{ section.settings.button_url }}"
        class="btn btn--primary"
        aria-label="{{ section.settings.button_label | escape }}"
      >
        {{ section.settings.button_label | escape }}
      </a>
    {%- endif -%}
  </div>
</section>

{% schema %}
{
  "name": "Hero Banner",
  "tag": "section",
  "settings": [
    {
      "type": "image_picker",
      "id": "image",
      "label": "Background Image"
    },
    {
      "type": "range",
      "id": "height",
      "label": "Section Height (vh)",
      "min": 40,
      "max": 100,
      "step": 5,
      "default": 80
    },
    {
      "type": "text",
      "id": "heading",
      "label": "Heading",
      "default": "Premium Award-Winning Honey"
    },
    {
      "type": "textarea",
      "id": "subheading",
      "label": "Subheading"
    },
    {
      "type": "text",
      "id": "button_label",
      "label": "Button Label",
      "default": "Shop Now"
    },
    {
      "type": "url",
      "id": "button_url",
      "label": "Button URL"
    }
  ],
  "presets": [{ "name": "Hero Banner" }]
}
{% endschema %}
```

---

## Metafields & Metaobjects

### Product FAQ via Metafields

```liquid
{%- comment -%} snippets/product-faq.liquid {%- endcomment -%}
{%- assign faqs = product.metafields.custom.faqs.value -%}

{%- if faqs != blank -%}
  <div class="product-faq" id="product-faq">
    <h2 class="product-faq__heading">Frequently Asked Questions</h2>
    <dl class="faq-list" itemscope itemtype="https://schema.org/FAQPage">
      {%- for faq in faqs -%}
        <div
          class="faq-item"
          itemprop="mainEntity"
          itemscope
          itemtype="https://schema.org/Question"
        >
          <dt class="faq-item__question" itemprop="name">
            {{ faq.question | escape }}
          </dt>
          <dd
            class="faq-item__answer"
            itemprop="acceptedAnswer"
            itemscope
            itemtype="https://schema.org/Answer"
          >
            <span itemprop="text">{{ faq.answer }}</span>
          </dd>
        </div>
      {%- endfor -%}
    </dl>
  </div>
{%- endif -%}
```

### Metafield Definition Setup (CLI)

```bash
# Create FAQ metafield definition
shopify metafield definition create \
  --namespace custom \
  --key faqs \
  --type json \
  --owner-type PRODUCT \
  --name "Product FAQs"
```

---

## Performance Optimization

### Image Handling

```liquid
{%- comment -%} Always use Shopify's image_url + image_tag filters {%- endcomment -%}

{{
  product.featured_image
  | image_url: width: 800
  | image_tag:
    loading: 'lazy',
    widths: '165, 360, 533, 720, 940, 1066',
    sizes: '(min-width: 1200px) 550px, (min-width: 750px) calc((100vw - 130px) / 2), calc((100vw - 50px) / 2)',
    class: 'product-image',
    alt: product.featured_image.alt | escape
}}

{%- comment -%} Hero image: eager + fetchpriority high {%- endcomment -%}
{{
  section.settings.image
  | image_url: width: 1920
  | image_tag:
    loading: 'eager',
    fetchpriority: 'high',
    widths: '375, 750, 1100, 1500, 1920',
    sizes: '100vw'
}}
```

### Script Loading Strategy

```liquid
{%- comment -%} layout/theme.liquid — script loading rules {%- endcomment -%}

{%- comment -%} Critical: inline only above-fold CSS {%- endcomment -%}
<style>
  /* Critical CSS inlined here — above fold only */
</style>

{%- comment -%} Defer all non-critical JS {%- endcomment -%}
<script src="{{ 'theme.js' | asset_url }}" defer></script>

{%- comment -%} Third-party apps: load on interaction {%- endcomment -%}
<script>
  // Load reviews widget only when visible
  const reviewObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        // Load Judge.me async
        const script = document.createElement('script');
        script.src = '{{ shop.metafields.judgeme.widget_url }}';
        script.async = true;
        document.head.appendChild(script);
        reviewObserver.disconnect();
      }
    });
  });
  const reviewTarget = document.querySelector('.judgeme-widget');
  if (reviewTarget) reviewObserver.observe(reviewTarget);
</script>
```

---

## SEO Implementation

### Product Structured Data

```liquid
{%- comment -%} snippets/product-jsonld.liquid {%- endcomment -%}
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": {{ product.title | json }},
  "description": {{ product.description | strip_html | truncate: 500 | json }},
  "image": [
    {%- for image in product.images limit: 5 -%}
      {{ image | image_url: width: 1200 | prepend: 'https:' | json }}
      {%- unless forloop.last -%},{%- endunless -%}
    {%- endfor -%}
  ],
  "sku": {{ product.selected_or_first_available_variant.sku | json }},
  "brand": {
    "@type": "Brand",
    "name": {{ shop.name | json }}
  },
  "offers": {
    "@type": "Offer",
    "url": {{ canonical_url | json }},
    "priceCurrency": {{ cart.currency.iso_code | json }},
    "price": {{ product.selected_or_first_available_variant.price | money_without_currency | json }},
    "availability": {%- if product.available -%}"https://schema.org/InStock"{%- else -%}"https://schema.org/OutOfStock"{%- endif -%},
    "seller": {
      "@type": "Organization",
      "name": {{ shop.name | json }}
    }
  }
  {%- if product.metafields.reviews.rating.value != blank -%}
  ,
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": {{ product.metafields.reviews.rating.value | json }},
    "reviewCount": {{ product.metafields.reviews.rating_count.value | json }}
  }
  {%- endif -%}
}
</script>
```

### Canonical & Meta Tags

```liquid
{%- comment -%} layout/theme.liquid <head> {%- endcomment -%}
<title>
  {%- if request.page_type == 'index' -%}
    {{ shop.name }}{% if page_title != shop.name %} — {{ page_title }}{% endif %}
  {%- else -%}
    {{ page_title }}{% unless page_title contains shop.name %} — {{ shop.name }}{% endunless %}
  {%- endif -%}
</title>

{%- if page_description -%}
  <meta name="description" content="{{ page_description | escape }}">
{%- endif -%}

<link rel="canonical" href="{{ canonical_url }}">

{%- comment -%} hreflang for Shopify Markets {%- endcomment -%}
{%- if localization.available_languages.size > 1 -%}
  {%- for language in localization.available_languages -%}
    <link
      rel="alternate"
      hreflang="{{ language.iso_code }}"
      href="{{ request.origin }}{{ request.path }}{% if language.iso_code != shop.primary_locale %}?locale={{ language.iso_code }}{% endif %}"
    >
  {%- endfor -%}
{%- endif -%}
```

---

## WCAG 2.1 AA Compliance

### Color Contrast Rules

```css
/* Minimum contrast ratios */
/* Normal text (< 18px): 4.5:1 */
/* Large text (≥ 18px or bold ≥ 14px): 3:1 */
/* UI components and graphics: 3:1 */

:root {
  --color-primary: #315329; /* Dark green */
  --color-on-primary: #ffffff; /* White — contrast 8.1:1 ✓ AAA */
  --color-background: #ffffff;
  --color-text: #1a1a1a; /* Near black — contrast 16.1:1 ✓ AAA */
  --color-text-muted: #595959; /* Muted — contrast 7:1 ✓ AA */
}
```

### Focus & Keyboard Navigation

```css
/* Never remove focus outlines — enhance them */
:focus-visible {
  outline: 3px solid var(--color-primary);
  outline-offset: 3px;
  border-radius: 2px;
}

/* Skip to content link */
.skip-link {
  position: absolute;
  top: -100%;
  left: 1rem;
  background: var(--color-primary);
  color: var(--color-on-primary);
  padding: 0.5rem 1rem;
  z-index: 9999;
  border-radius: 0 0 4px 4px;
}
.skip-link:focus {
  top: 0;
}
```

```liquid
{%- comment -%} layout/theme.liquid — skip link (first element in <body>) {%- endcomment -%}
<a href="#main-content" class="skip-link">Skip to content</a>
```

---

## App Integration Patterns

### Judge.me Reviews (Async)

```liquid
{%- comment -%} snippets/judgeme-reviews.liquid {%- endcomment -%}
<div
  class="judgeme-widget"
  data-id="{{ product.id }}"
  data-template="#judgeme-template-{{ product.id }}"
  style="min-height: 200px;"
  aria-label="Customer reviews for {{ product.title | escape }}"
>
  <div class="reviews-loading" aria-live="polite">Loading reviews...</div>
</div>
```

```liquid
{%- comment -%} Load script only on pages with reviews widget {%- endcomment -%}
{%- if request.page_type == 'product' -%}
  <script>
    document.addEventListener('DOMContentLoaded', function() {
      // Defer Judge.me load until idle
      if ('requestIdleCallback' in window) {
        requestIdleCallback(loadJudgeMe);
      } else {
        setTimeout(loadJudgeMe, 2000);
      }
      function loadJudgeMe() {
        const s = document.createElement('script');
        s.src = 'https://cdn.judge.me/assets/installed.js';
        s.async = true;
        document.head.appendChild(s);
      }
    });
  </script>
{%- endif -%}
```

### Omnisend Newsletter Block

```liquid
{%- comment -%} sections/newsletter-block.liquid {%- endcomment -%}
<section class="newsletter-section" id="section-{{ section.id }}">
  <div class="container newsletter-container">
    {%- if section.settings.heading != blank -%}
      <h2 class="newsletter-heading">{{ section.settings.heading | escape }}</h2>
    {%- endif -%}
    {%- if section.settings.subtext != blank -%}
      <p class="newsletter-subtext">{{ section.settings.subtext | escape }}</p>
    {%- endif -%}

    {%- comment -%} Omnisend embedded form placeholder {%- endcomment -%}
    <div class="omnisend-form" data-omnisend-form-id="{{ section.settings.form_id }}"></div>
  </div>
</section>

{% schema %}
{
  "name": "Newsletter Block",
  "settings": [
    {
      "type": "text",
      "id": "heading",
      "label": "Heading",
      "default": "Join Our Community"
    },
    {
      "type": "textarea",
      "id": "subtext",
      "label": "Subtext"
    },
    {
      "type": "text",
      "id": "form_id",
      "label": "Omnisend Form ID"
    }
  ],
  "presets": [{ "name": "Newsletter Block" }]
}
{% endschema %}
```

---

## Claude Code Task Prompts

Use these exact prompts when running Claude Code sessions:

### Task 1 — Theme Architecture

```
Read CLAUDE.md and PRD.md section 4.1.
Create JSON template files:
- templates/index.json
- templates/collection.json
- templates/product.json
- templates/page.about.json
- templates/page.faq.json
Use sections-everywhere. No hardcoded content.
List all section slots needed per template.
```

### Task 2 — Homepage

```
Read CLAUDE.md and PRD.md section 4.4.
Create sections:
- sections/homepage-hero.liquid (WebP, fetchpriority high, CLS < 0.1)
- sections/trust-bar.liquid (Great Taste Awards, reviews count, UK packed, Organic)
- sections/collection-grid.liquid
- sections/newsletter-block.liquid (Omnisend placeholder)
All sections: schema blocks, mobile-first, no hardcoded content.
```

### Task 3 — Product Page (PDP)

```
Read CLAUDE.md and PRD.md section 4.6.
Create:
- sections/product-hero.liquid (H1, add-to-cart, delivery summary above fold)
- snippets/product-faq.liquid (metafields-driven, editable via admin)
- snippets/product-certifications.liquid (icon grid)
- snippets/product-jsonld.liquid (Product schema with rating)
- snippets/judgeme-reviews.liquid (async load)
Reviews async. FAQ metafield-driven. Structured data valid.
```

### Task 4 — SEO

```
Read CLAUDE.md and PRD.md section 4.3.
Audit all templates in /templates:
1. Confirm single H1 per template
2. Add canonical tag logic to layout/theme.liquid
3. Add JSON-LD structured data blocks
4. Meta description via metafield fallback to page_description
5. hreflang for Shopify Markets
Output QA checklist per PRD 4.3 acceptance criteria.
```

### Task 5 — WCAG & Footer

```
Read CLAUDE.md and PRD.md section 4.9.
Create sections/footer.liquid:
- Background: #315329, Text: #FFFFFF (contrast 8.1:1)
- Keyboard navigable (focus-visible styles)
- Skip-to-content link in layout/theme.liquid
- Logo isolation per brand guide
- WCAG AA minimum 4.5:1 on all text
Verify contrast ratios and output accessibility checklist.
```

### Task 6 — QA Checklist

```
Read CLAUDE.md and PRD.md section 4.11 (QA & Launch).
Review ALL files created this session.
Output full QA checklist:
- [ ] Mobile-first (375px) confirmed per section
- [ ] One H1 per template
- [ ] No render-blocking JS above fold
- [ ] All images lazy-loaded (except hero)
- [ ] Schema blocks present and testable
- [ ] Structured data validates
- [ ] Contrast ratios ≥ 4.5:1
- [ ] No console error risks
Flag anything requiring human review before push.
```

---

## QA Checklist (Pre-Launch)

### Performance

- [ ] Lighthouse Mobile score ≥ 70
- [ ] LCP < 2.5s
- [ ] CLS < 0.1
- [ ] INP < 200ms
- [ ] No unused app JS/CSS snippets
- [ ] Hero image < 200kb, WebP
- [ ] All images lazy-loaded (except above fold)
- [ ] No render-blocking scripts above fold

### SEO

- [ ] One H1 per template
- [ ] Canonical tags on all pages
- [ ] Product JSON-LD validates in Rich Results Tool
- [ ] Meta descriptions unique per page
- [ ] No broken internal links
- [ ] Sitemap.xml submitted to Search Console
- [ ] hreflang if multi-market

### Accessibility

- [ ] All text contrast ≥ 4.5:1
- [ ] Skip-to-content link present
- [ ] Focus-visible styles on all interactive elements
- [ ] All images have alt text
- [ ] Form labels associated with inputs
- [ ] ARIA roles where needed

### Functionality

- [ ] Add-to-cart works on PDP
- [ ] Bundle integration functional
- [ ] Reviews display on PDP and homepage
- [ ] Loyalty launcher visible
- [ ] Newsletter form submits
- [ ] Filters work on collection pages
- [ ] Mobile menu accessible

### Browser Testing

- [ ] iOS Safari (latest)
- [ ] Android Chrome (latest)
- [ ] Chrome desktop
- [ ] Firefox desktop
- [ ] Safari desktop
- [ ] Edge desktop

---

## Launch Checklist

```bash
# 1. Validate redirects
shopify theme check --path ./shopify/theme

# 2. Push to dev theme for QA
shopify theme push --theme-id DEV_THEME_ID

# 3. Run Lighthouse on dev theme URL
# Target: Mobile Performance ≥ 70

# 4. Validate structured data
# https://search.google.com/test/rich-results

# 5. Check Search Console — no new errors

# 6. Push to live
shopify theme push --live

# 7. Submit sitemap
# Google Search Console → Sitemaps → https://store.com/sitemap.xml

# 8. Monitor Search Console daily for 14 days
```

---

## Common Errors & Fixes

| Error                   | Cause                             | Fix                                                   |
| ----------------------- | --------------------------------- | ----------------------------------------------------- |
| CLS on hero             | Image dimensions missing          | Add `width` + `height` attrs to image_tag             |
| H1 duplication          | Section + template both render H1 | Audit templates, make H1 conditional                  |
| Reviews block page      | Judge.me loaded synchronously     | Use IntersectionObserver async load                   |
| Contrast fail on footer | Low-contrast color pair           | Use #315329 bg + #ffffff text                         |
| 404 post-launch         | URL changed without redirect      | Add 301 in Shopify Admin → Navigation → URL Redirects |
| JSON-LD invalid         | Missing required field            | Use Rich Results Test to identify field               |
| App JS blocking         | Script in `<head>` without defer  | Move to end of `<body>` or add `defer`                |

---

## Reference Files

Read these when you need deeper guidance:

- **`references/liquid-patterns.md`** — Pagination, metafield rendering, collection filters, cart AJAX
- **`references/performance.md`** — Critical CSS inlining, font loading, third-party script audit
- **`references/seo.md`** — Full structured data library, breadcrumbs, article schema, FAQ schema
- **`references/app-integrations.md`** — Smile.io launcher, Klaviyo, ReCharge snippets
- **`references/wcag.md`** — Full ARIA patterns, focus management, screen reader testing
