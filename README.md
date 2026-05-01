# Flat Subcategories

CSS-only Discourse theme component that flattens subcategory display on
the Boxes / Categories layouts.

## Behavior

- Subcategory pills / row text render at normal font-weight (400) instead
  of bold (600/700), so they read as secondary content.
- Parent box / category titles stay bold (700).
- Deeply nested subcategory lists (level-3 and deeper) are hidden — only
  direct children of a top-level category are visible.

## What this is a refactor of

Replaces the legacy "Flatten Boxes" component which used the deprecated
`<script type="text/discourse-plugin" version="0.8">` wrapper to:

1. `el.remove()` the deep `.subcategory .subcategories` lists from the
   DOM, repeated on every page-change and re-applied via a continuous
   `MutationObserver` on the categories container.
2. Strip the `with-subcategories` CSS class from `.subcategory`,
   `.category-box`, and `.category` elements, so Discourse's "no
   children" styles would re-apply.

Both jobs are now done in CSS:

- The deep lists are hidden via `display: none` instead of removed —
  same visual end-state, zero DOM mutation, no observer churn.
- The `with-subcategories` class strip is no longer needed: the only
  visual reason for that class (rendering the children list) is now
  hidden by the rule above, so the boxes look like leaves regardless
  of the class. If your theme adds extra `.with-subcategories`
  cosmetics that look wrong without children (e.g. a chevron toggle
  hint), add an override at the bottom of `common/common.scss`.

## Install

In Discourse admin → Customize → Themes → Components → **Install** →
**From a git repository**:

```
https://gitlab.com/Maxiii12/discourse-flat-subcategories.git
```

Then add the component to your active theme.

## File layout

```
about.json
common/common.scss
README.md
```

No JS, no settings, no locales — pure CSS.
