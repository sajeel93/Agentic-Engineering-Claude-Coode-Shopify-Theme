# Liquid Patterns Reference

## Table of Contents
1. Collection Filters (Native OS 2.0)
2. Pagination
3. Metafield Rendering
4. Cart AJAX Patterns
5. Conditional Content Blocks
6. Product Variants
7. Section Blocks (Repeatable)

---

## 1. Collection Filters (Native OS 2.0)

```liquid
{%- paginate collection.products by 24 -%}
<aside class="collection-filters" aria-label="Product filters">
  {%- for filter in collection.filters -%}
    <details class="filter-group" open>
      <summary>{{ filter.label }}</summary>
      {%- case filter.type -%}
        {%- when 'list' -%}
          <ul role="list">
            {%- for value in filter.values -%}
              <li>
                <label>
                  <input type="checkbox"
                    name="{{ value.param_name }}"
                    value="{{ value.value }}"
                    {% if value.active %}checked{% endif %}
                    {% if value.count == 0 and value.active == false %}disabled{% endif %}>
                  {{ value.label }} ({{ value.count }})
                </label>
              </li>
            {%- endfor -%}
          </ul>
        {%- when 'price_range' -%}
          <input type="number" name="{{ filter.min_value.param_name }}"
            value="{{ filter.min_value.value | money_without_currency }}"
            min="{{ filter.range_min | money_without_currency }}"
            max="{{ filter.range_max | money_without_currency }}">
          <input type="number" name="{{ filter.max_value.param_name }}"
            value="{{ filter.max_value.value | money_without_currency }}"
            min="{{ filter.range_min | money_without_currency }}"
            max="{{ filter.range_max | money_without_currency }}">
      {%- endcase -%}
    </details>
  {%- endfor -%}
</aside>
{%- endpaginate -%}
```

---

## 2. Metafield Rendering

```liquid
{{ product.metafields.custom.subtitle.value }}

{%- assign benefits = product.metafields.custom.benefits.value -%}
{%- if benefits != blank -%}
  <ul>
    {%- for benefit in benefits -%}
      <li>{{ benefit | escape }}</li>
    {%- endfor -%}
  </ul>
{%- endif -%}
```

---

## 3. Cart AJAX

```javascript
async function addToCart(variantId, quantity = 1) {
  const response = await fetch('/cart/add.js', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ id: variantId, quantity })
  });
  return await response.json();
}
```

---

## 4. Section Blocks Pattern

```liquid
{%- for block in section.blocks -%}
  {%- case block.type -%}
    {%- when 'feature' -%}
      <div {{ block.shopify_attributes }}>
        <h3>{{ block.settings.title | escape }}</h3>
        <p>{{ block.settings.text | escape }}</p>
      </div>
  {%- endcase -%}
{%- endfor -%}
```
