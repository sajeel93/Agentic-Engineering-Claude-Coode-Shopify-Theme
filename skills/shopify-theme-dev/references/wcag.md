# WCAG 2.1 AA Reference

## Contrast Ratios
Normal text (under 18px): minimum 4.5:1
Large text (18px+ or bold 14px+): minimum 3:1
UI components and graphics: minimum 3:1

## Latin Honey Shop Color Pairs
#315329 (bg) + #ffffff (text): 8.1:1 — AAA pass
#1a1a1a (text) + #ffffff (bg): 16.1:1 — AAA pass
#595959 (muted text) + #ffffff (bg): 7:1 — AA pass

## Focus Styles
:focus-visible { outline: 3px solid var(--color-primary); outline-offset: 3px; }
Never set outline: none without providing an alternative.

## Skip Link (first element in body)
<a href="#main-content" class="skip-link">Skip to content</a>
CSS: position absolute, top -100%, shows on focus.

## ARIA Rules
Add aria-label to icon-only buttons.
Add aria-label to sections (aria-label="{{ section.settings.heading }}")
Add aria-current="page" to active navigation items.
Add aria-live="polite" to cart count and dynamic regions.

## Image Alt Text
Decorative images: alt="" (empty string, not missing)
Product images: use product.featured_image.alt or product.title
Icons used as links: describe the action, not the icon

## Keyboard Navigation Checklist
- [ ] Tab through entire page in logical order
- [ ] All links and buttons reachable by keyboard
- [ ] Dropdowns openable and closeable by keyboard
- [ ] Cart drawer closeable with Escape key
- [ ] Modal dialogs trap focus while open
- [ ] No keyboard traps (user can always navigate away)
