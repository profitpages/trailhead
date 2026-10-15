# Trailhead: Shopify OS 2.0 theme for outdoor, camping & hiking gear

A rugged, trustworthy outdoor-retail theme converted from the Canva design "Adventurous camping and hiking Shopify theme".
It features a pine and signal-orange palette, condensed caps display type, topographic texture, and gear-first product pages.

- **Merchant setup, metafields, limitations and the QA checklist:** [GETTING-STARTED.md](GETTING-STARTED.md)
- **Design analysis (Stage 1), including the Canva issues fixed in the theme:** [`_design-source/ANALYSIS.md`](_design-source/ANALYSIS.md)

## Structure
```
assets/      theme.css (tokens, components, texture system) · theme.js (vanilla, no dependencies) ·
             component-product.css · section-hero.css · section-trailhead.css · section-story.css ·
             section-collection.css · section-content.css · section-features.css · section-*.css (loaded by their sections)
config/      settings_schema.json (8 color schemes, 3-font typography, layout, texture, cards, cart…) · settings_data.json
layout/      theme.liquid · password.liquid
locales/     en.default.json
sections/    header-group.json · footer-group.json · 75 sections (main-*, hero, collection-tiles, collection-tabs, spec-tiles, …)
snippets/    product-card (4 styles) · price · badge · rating · icon (outdoor set) · button · responsive-image ·
             product-form · variant-picker · cart-item · cart-summary · pagination · breadcrumb ·
             cosmetic-art (gear line-art placeholders) · decor (topo lines + grain) · …
templates/   JSON templates + customers/* + gift_card.liquid
```

## Develop
```bash
shopify theme dev --store <store>.myshopify.com
shopify theme check
```
Push only the files you changed, so edits made in the theme editor aren't overwritten:
```bash
shopify theme push --store <store>.myshopify.com --theme <id> --only sections/hero.liquid
```
When a section gains new settings, push the section before (or separately from) the templates that use them.

## Release zip
Zip `assets config layout locales sections snippets templates` with forward-slash paths. Leave out
the `templates/index.sections-demo*.json` QA pages.

## Keeping in step with the store builder

The store builder's copy (`store-builder/themes/trailhead/src`) is the live version. It has these, applied there:
- the hardening passes
- the theme editor in nine languages (`t:` keys, `locales/*.schema.json`)
- the add-ons kits in `scripts/theme-addons`, including the product-information blocks: Emoji benefits, Urgency text, Clickable discount, Shipping checkpoints and Quantity selector

This repo was synced from that copy on 2026-10-15.

After changing files here:
1. Commit, then import the theme: `node scripts/import-theme.mjs trailhead ../trailhead-outdoor-theme`
2. Key and translate any new editor labels:
   - `node scripts/theme-schema-i18n.mjs trailhead`
   - `railway run node scripts/i18n-translate.mjs schema`
3. Copy `themes/trailhead/src` back here, so the two stay identical.

Never import an older checkout of this repo: it would undo the fixes made in the app.
