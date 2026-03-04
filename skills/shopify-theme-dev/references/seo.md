# SEO Reference — Shopify Structured Data Library

## Validate at: https://search.google.com/test/rich-results

---

## Canonical Tag (layout/theme.liquid)

```liquid
<link rel="canonical" href="{{ canonical_url }}">
```

---

## Meta Title Pattern

```liquid
<title>
  {%- if request.page_type == 'index' -%}
    {{ shop.name }}{% if page_title != shop.name %} — {{ page_title }}{% endif %}
  {%- else -%}
    {{ page_title }}{% unless page_title contains shop.name %} — {{ shop.name }}{% endunless %}
  {%- endif -%}
</title>
```

Max 60 chars. Unique per page. Primary keyword first.

---

## Meta Description Pattern

```liquid
{%- if page_description -%}
  <meta name="description" content="{{ page_description | escape }}">
{%- elsif product.metafields.global.description_tag.value -%}
  <meta name="description" content="{{ product.metafields.global.description_tag.value | escape }}">
{%- endif -%}
```

Max 155 chars. Unique per page. Includes primary keyword.

---

## hreflang for Shopify Markets

```liquid
{%- if localization.available_languages.size > 1 -%}
  {%- for language in localization.available_languages -%}
    <link
      rel="alternate"
      hreflang="{{ language.iso_code }}"
      href="{{ request.origin }}{{ request.path }}{%- if language.iso_code != shop.primary_locale -%}?locale={{ language.iso_code }}{%- endif -%}"
    >
  {%- endfor -%}
  <link rel="alternate" hreflang="x-default" href="{{ request.origin }}{{ request.path }}">
{%- endif -%}
```

---

## Product JSON-LD (snippets/product-jsonld.liquid)

```liquid
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": {{ product.title | json }},
  "description": {{ product.description | strip_html | truncate: 500 | json }},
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
    "availability": "https://schema.org/{%- if product.available -%}InStock{%- else -%}OutOfStock{%- endif -%}"
  }
  {%- if product.metafields.reviews.rating.value != blank -%},
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": {{ product.metafields.reviews.rating.value | json }},
    "reviewCount": {{ product.metafields.reviews.rating_count.value | json }}
  }
  {%- endif -%}
}
</script>
```

---

## BreadcrumbList JSON-LD

```liquid
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": {{ shop.url | json }}
    }
    {%- if collection -%},
    {
      "@type": "ListItem",
      "position": 2,
      "name": {{ collection.title | json }},
      "item": {{ collection.url | prepend: shop.url | json }}
    }
    {%- endif -%}
    {%- if product -%},
    {
      "@type": "ListItem",
      "position": 3,
      "name": {{ product.title | json }}
    }
    {%- endif -%}
  ]
}
</script>
```

---

## FAQ JSON-LD (from metafields)

```liquid
{%- assign faqs = product.metafields.custom.faqs.value -%}
{%- if faqs != blank -%}
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {%- for faq in faqs -%}
    {
      "@type": "Question",
      "name": {{ faq.question | json }},
      "acceptedAnswer": {
        "@type": "Answer",
        "text": {{ faq.answer | json }}
      }
    }{%- unless forloop.last -%},{%- endunless -%}
    {%- endfor -%}
  ]
}
</script>
{%- endif -%}
```

---

## Article JSON-LD

```liquid
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": {{ article.title | json }},
  "datePublished": "{{ article.published_at | date: '%Y-%m-%dT%H:%M:%S' }}",
  "dateModified": "{{ article.updated_at | date: '%Y-%m-%dT%H:%M:%S' }}",
  "author": {
    "@type": "Person",
    "name": {{ article.author | json }}
  },
  "publisher": {
    "@type": "Organization",
    "name": {{ shop.name | json }}
  },
  "image": {
    "@type": "ImageObject",
    "url": {{ article.image | image_url: width: 1200 | prepend: 'https:' | json }}
  }
}
</script>
```

---

## SEO QA Checklist

- [ ] One H1 per page (no duplicates, never missing)
- [ ] Canonical tag on every page
- [ ] Product JSON-LD validates in Rich Results Tool
- [ ] Meta title unique per page, under 60 chars
- [ ] Meta description unique per page, under 155 chars
- [ ] BreadcrumbList on product and collection pages
- [ ] hreflang correct for all markets
- [ ] No broken internal links
- [ ] Sitemap.xml submitted post-launch
- [ ] robots.txt allows crawling of key pages
- [ ] Collection pages have 150-300 words unique SEO text
