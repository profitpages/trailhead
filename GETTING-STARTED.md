# Trailhead: setup guide

An outdoor-retail theme for Shopify Online Store 2.0, built for camping, hiking and adventure gear. It pairs a pine and
signal-orange palette with condensed caps display type, topographic contour texture, and gear-first product pages.

## 1. Install
1. Go to **Online Store › Themes › Add theme › Upload zip file** and choose `trailhead-outdoor-theme.zip`.
2. Click **Customize**. Every section, block, color and font can be changed there.
3. *(Developers)* Run `shopify theme dev --store your-store.myshopify.com` from this folder for a live preview.

**External dependencies:** none. No JavaScript libraries are used. The fonts (Roboto Condensed, Fraunces and Fira Sans) load from
Google Fonts. To use Shopify's font library instead, untick *Theme settings › Typography › Use Trailhead fonts*; you can then pick display,
title and body fonts separately. *Typography › Section titles* switches section headings between condensed caps and serif.

## 2. Required assets (your own photography)
Until you add photos, the theme shows field-sketch line drawings of gear (tent, pack, boot, lantern…). Replace them with:

| Where | Image | Tip |
|---|---|---|
| Hero | Wide landscape | 2400px+ wide. The left side is shaded for text. An optional mobile crop is supported |
| Gear by the mission / Shop by adventure | One per collection tile | Uses the collection image by default |
| Our responsibility, field notes | Lifestyle photos | Landscape 4:3 |
| Collection banner | Defaults to the **collection image** | Wide landscape |
| Product gallery | Product media | Landscape 5:4 works best. Video and 3D are supported |
| Field stories | 4 portrait photos | Multicolumn "open" style |
| Testimonials | Customer avatars (optional) | Square crops |

## 3. Color schemes
| Scheme | Name | Used for |
|---|---|---|
| 1 | Cream | Page background |
| 2 | Paper | Spec tiles, FAQ, menus |
| 3 | Sand | Best sellers band, "Complete the kit", panels |
| 4 | Sage | Statement strip |
| 5 | Pine | Announcement, hero, backcountry band, adventure tiles |
| 6 | Forest | Testimonials |
| 7 | Night | Newsletter and footer |
| 8 | Ember | Orange newsletter band |

The primary button (orange) and the secondary pine button are set in *Theme settings › Colors*. The product badge colors,
the gold "field tested" badge and the stars are there too. Badge text drives the color automatically: *Field tested* is gold, and *Limited run* and *New color* are orange.

## 4. Menus (Online Store › Navigation)
- **Main menu**, for example: Shop · Camping · Hiking · Clothing · Guides. Nested items become dropdowns, or a mega menu when there's a third level.
- **Footer** menu (Shipping & returns, Gear care, Contact). The footer's first column uses the main menu, and the last column is a text block.
- *Header › Menu style* defaults to uppercase. *Logo & favicon › Show mountain mark* toggles the circular logo mark.

## 5. Product page
The info column holds, in order: badge and share, title, rating, price, short description, **Highlights card**,
colour/size pills, quantity with live stock ("In stock · ships in 1–2 business days"), Add to cart and Buy it now, the
reassurance line, and the **accordions** (Why you'll love it, Specs, What's included, Shipping & returns, Care).
The accordions sit directly under the buy box and the gallery stays sticky, so the gaps in the Canva mock-up are gone.

Below that come: the backcountry standard (pine and topo), Reviews, Complete the kit, **Specs at a glance**, Field notes,
Built with intention, Find your basecamp (comparison table), Field stories, FAQ, Complete your camp, Recently viewed and the newsletter.

## 6. Product metafields (optional, recommended)
**Settings › Custom data › Products › Add definition**

| Name | Namespace & key | Type | Used by |
|---|---|---|---|
| Subtitle | `custom.subtitle` | Single line text | Type label on field cards |
| Badge | `custom.badge` | Single line text | Card badge and PDP pill ("Weatherproof", "Field tested", "Limited run"). A `badge:New` tag also works |
| Highlights | `custom.highlights` | List of single line text | Highlights card on the product page |
| Image caption | `custom.media_badge` | Single line text | Chip on the main product image ("Built for the weather") |
| Specs | `custom.trail_weight`, `custom.sleeps`, `custom.packed_size`, `custom.waterproof`, `custom.season` | Single line text | **Specs at a glance**: connect each tile with the dynamic-source button |
| What's included | `custom.included` | Rich text | Accordion |
| Care | `custom.care` | Rich text | Accordion |
| Best for | `custom.skin_type` (key kept for compatibility) | List of single line text | "Best for" section |

Empty rows, tiles and blocks hide automatically.

## 7. Apps (free)
- **Shopify Search & Discovery**: filters for the toolbar dropdowns (category, price, rating, availability…) and the
  complementary products in **Complete your camp**.
- **A reviews app** (Judge.me, Okendo, Shopify Product Reviews…): stars on cards ("★ 4.9 · 124 reviews") and the review
  summary come from the standard `reviews.rating` metafields. Add the app's block inside the **Reviews** section, and set the
  *Write a review* link. The theme never shows invented reviews.

## 8. Collection page
- **Collection banner:** a photo banner (tagline and CTA) plus an intro with breadcrumb, the collection title/description and category chips (blocks).
- **Product grid › Filter layout:**
  - *Dropdown bar* (default, as in the Canva): filters open as dropdowns in the sand toolbar, and as a bottom sheet on phones.
  - *Drawer*: a Filter button that opens a side drawer.
  - *Sidebar*: filters in a column on desktop.
- Card style *Field* shows the product type, rating with count, price with stock, and a full-width Quick add.
- The in-grid promo can be a full-row banner (default) or a two-column card.

## 9. Sections
**Home (Canva order):** Hero · Collection tiles · Collection tabs (best sellers by collection) · Image with text (band) ·
Blog posts (field notes) · Testimonials · Newsletter.

**Also included:**
- **Merchandising:** Trust strip, Shop by activity, Featured products (Trail / Field / Kit / Compact cards), Featured product, Promotional cards, Countdown.
- **Gear and specs:** Feature tabs, How it works, Step tabs, Specs at a glance, Comparison table, Best for, Gear finder quiz.
- **Storytelling:** Made without, Stats, Before/after (repair), Founder's note, Timeline, Editorial collage, Visit/gear fitting.
- **Product discovery:** Shop the camp (hotspots), Day/overnight kit, Complete your kit (bundle).
- **Layout and media:** Slideshow, Multirow, Multicolumn, Rich text, Video, Video reviews, Shoppable gallery, Press & logos, Scrolling text, Custom Liquid.

## 10. Known limitations
- Review cards and rating breakdown bars come from your reviews app's block, because Shopify doesn't expose them to themes.
- The browser wishlist and recently viewed lists live on the shopper's device.
- Filter dropdowns submit when a value changes. The page reloads with the new filter, which keeps URLs shareable and search-friendly.
- `templates/index.sections-demo*.json` are QA pages (`?view=sections-demo` and `-2`) and are excluded from the release zip.

## 11. QA checklist (verified on a development store)
- [x] Online Store 2.0 architecture: sections everywhere, `{% schema %}` with settings, blocks and presets
- [x] JSON templates (index, product, collection, list-collections, cart, search, page, page.contact, page.wishlist, blog, article, 404, password, customers/*)
- [x] Section groups (header-group and footer-group) rendered from `layout/theme.liquid`
- [x] Theme Editor customization: 8 color schemes, block reordering, presets
- [x] Dynamic products, collections and navigation (Shopify menus with a fallback)
- [x] Product variants: colour pills with swatch dots, price/stock/image sync, sold-out state
- [x] Functional cart: add, quantity, remove, free-shipping bar, empty state (AJAX Cart API)
- [x] Cart drawer and cart page
- [x] Collection filtering (dropdown bar / drawer / sidebar), sorting, load more
- [x] Search page and predictive search
- [x] Product recommendations (related and complementary)
- [x] Responsive: 1440 / 1280 / 1024 / 768 / 390 / 375 / 320, no horizontal overflow
- [x] Accessibility: semantic landmarks, one h1 per page, labelled controls, keyboard tabs and dropdowns (Escape closes), focus rings, reduced-motion support
- [x] SEO: dynamic titles and meta, canonical URLs, Open Graph, Product / Breadcrumb / FAQ structured data
- [x] Performance: no frameworks, vanilla JS, per-section CSS, responsive `image_url` / `image_tag`, lazy loading below the fold
- [x] Texture & depth: topographic contour lines, film grain, compass seal, card lift and image zoom
- [x] Custom Liquid section
- [x] Shopify Theme Check: 0 offenses
