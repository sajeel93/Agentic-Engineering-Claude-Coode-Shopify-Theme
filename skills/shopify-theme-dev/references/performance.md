# Performance Reference — Core Web Vitals for Shopify

## Targets
- LCP: under 2.5s
- CLS: under 0.1
- INP: under 200ms
- Lighthouse Mobile: 70+
- Hero image: under 200kb

## Image Rules
- Hero: loading=eager, fetchpriority=high
- All others: loading=lazy
- Always set width + height on image_tag to prevent CLS
- Use Shopify image_url filter — never hardcode CDN URLs
- Include widths parameter for responsive srcset

## Script Loading Rules
- Main theme JS: defer attribute
- Third-party apps: IntersectionObserver or first-interaction load
- Never load app scripts in head without async or defer
- Audit unused JS with Chrome DevTools Coverage tab before launch

## Font Loading
- Preconnect to fonts.shopifycdn.com in head
- Preload critical woff2 font file with rel=preload
- font-display: swap on all at-font-face rules

## CLS Prevention
- Set aspect-ratio on all image containers
- Set min-height on hero section before image loads
- Reserve space for dynamic regions (cart count, reviews widget)

## Script Audit Checklist (Pre-Launch)
- Remove all unused app snippets from snippets/ directory
- No script src tags without async or defer
- Judge.me loads via IntersectionObserver
- Smile.io loads on first user interaction
- Omnisend loads deferred
- No duplicate analytics pixels (use GTM as single container)
- Font files preloaded with font-display swap
- Hero image has loading=eager and fetchpriority=high
