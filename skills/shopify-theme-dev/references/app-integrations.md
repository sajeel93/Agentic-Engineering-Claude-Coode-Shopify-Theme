# App Integrations Reference

## Judge.me Reviews
Load async via IntersectionObserver on product pages only.
Widget: class="judgeme-widget" data-id="{{ product.id }}"

## Smile.io Loyalty
Load on first user interaction (mousedown/touchstart).
Launcher: fixed bottom corner or inline loyalty section.

## Omnisend Email
Embed form via Omnisend form ID in data attribute.
Load deferred in layout/theme.liquid.

## Shopify Bundles (Native)
Use native Shopify bundles — no third-party JS.
Test add-to-cart with bundle before launch.

## Rule
Profile all app JS. If any app drops Lighthouse Mobile below 70, evaluate alternative.
