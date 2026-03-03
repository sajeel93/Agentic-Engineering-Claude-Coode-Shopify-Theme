# CLAUDE.md — Latin Honey Shop

## Project Overview

Shopify OS 2.0 theme redesign for Latin Honey Shop (Phase 1).
Full requirements in: ./PRD.md

## Tech Stack

- Platform: Shopify Online Store 2.0
- Theme: Sleek (or approved alternative)
- Templates: JSON format only
- No hardcoded Liquid content

## Core Rules (Never Break These)

1. Mobile-first. Every component tested at 375px first.
2. No render-blocking JS above the fold.
3. All images: WebP with fallback, lazy-loaded, < 200kb for hero.
4. One H1 per page — no exceptions.
5. WCAG AA contrast minimum 4.5:1 everywhere.
6. Preserve all existing URLs. Use 301 redirects if any change.
7. No inline styles — use CSS custom properties or theme settings.

## Brand Colors

- Primary Green: #315329
- Text on Green: #FFFFFF (white)
- Footer background: #315329

## File Conventions

- Snippets: kebab-case (e.g., trust-bar.liquid)
- Sections: descriptive names (e.g., homepage-hero.liquid)
- JSON templates: match Shopify defaults

## Definition of Done (Per Task)

- Lighthouse mobile score checked
- No console errors
- Tested on iOS Safari + Android Chrome
- Acceptance criteria in PRD met

```

---

### STEP 3 — Break the PRD Into Claude Code Tasks

Don't give Claude the whole PRD at once. Create **individual task prompts** per milestone:

#### Task 1 — Theme Architecture
```

Read CLAUDE.md and PRD section 4.1.
Set up the JSON template structure for:

- index.json (homepage)
- collection.json
- product.json
- page.about.json
- page.faq.json

Each template must use sections-everywhere architecture.
Output the file list with a brief explanation of each section slot.

```

#### Task 2 — Homepage Sections
```

Read CLAUDE.md and PRD section 4.4.
Build the following Shopify liquid sections for the homepage:

1. homepage-hero.liquid (with CTA, WebP image, CLS < 0.1)
2. trust-bar.liquid (Great Taste Awards, 2800+ reviews, UK packed, Organic)
3. collection-grid.liquid
4. newsletter-block.liquid (Omnisend form placeholder)

Rules from CLAUDE.md apply. Output each file separately.

```

#### Task 3 — Product Page (PDP)
```

Read CLAUDE.md and PRD section 4.6.
Build product page sections:

- product-hero with H1, add-to-cart, delivery summary
- product-faq.liquid using metafields (editable via admin)
- product-certifications.liquid (icon grid)
- product-reviews.liquid (Judge.me async placeholder)

Structured data: output Product JSON-LD snippet separately.

```

#### Task 4 — SEO Implementation
```

Read CLAUDE.md and PRD section 4.3.
For each template (index, collection, product, page):

1. Verify single H1 placement
2. Add canonical tag logic
3. Add JSON-LD structured data blocks
4. Add metafield-driven meta description support

Output a checklist confirming each acceptance criterion from PRD 4.3.
