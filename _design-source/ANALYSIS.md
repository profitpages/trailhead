# Trailhead: design analysis (Stage 1)

Source: Canva site `wonderland-toys.my.canva.site/adventurous-camping-and-hiking-shopify-theme/` (home, `/page-2` product, `/page-3` collection).
The source is Canva Code embeds (`_assets/remote/embed/codelet/<id>/index.html`, Tailwind 3). Captures are in `screens/`; extracted CSS and copy are in `home|product|collection.css/.json`.

## Personality
Rugged, trustworthy outdoor retail. It has a deep pine and ink palette, a signal-orange call to action, warm cream and sand paper tones,
topographic contour lines, film-grain texture, condensed uppercase display type and honest editorial copy. It feels
technical (spec tiles, comparison tables, field-tested badges) yet human (field notes, community stories).

## Unifying the three pages
The Canva pages carry three brand names (Trailhead / Northbound / Ridge & Roam) and two heading families. The theme unifies them:
- **Brand:** the store name drives the wordmark, and the demo copy follows "Trailhead" (homepage).
- **Type:** *Roboto Condensed* 700–800 uppercase for display and section titles (home), *Fraunces* 600–700 for product
  titles, card titles and editorial headings (product and collection), and *Fira Sans* for body and UI. A theme setting switches section titles to serif.

## Color system
| Token | Hex | Use |
|---|---|---|
| Pine | `#173b32` | Announcement, primary dark bands, secondary buttons, badges |
| Forest | `#26332d` / `#1d2b26` | Testimonials band, newsletter |
| Night | `#13241e` | Footer |
| Ink | `#19201d` | Text |
| Cream | `#f7f4ed` | Page background |
| Paper | `#fbf8f1` | Product card bodies, tables |
| Sand | `#e9dfca` / `#ded1bb` | Alternate bands, panels |
| Sage | `#dde5d6` | Statement strip, sustainability tiles |
| Orange | `#ee5a24` | Primary CTA, kickers, stars, active nav underline |
| Moss | `#4b6551` | Secondary accent |
| Gold | `#e2b04a` | "Field tested" badge |

These become 8 color schemes: Cream, Paper, Sand, Sage, Pine, Forest, Night and Ember (orange).

## Shape, texture, motion
- Radii: home and collection cards are near-square (2–4px); PDP media and panels are soft (16–24px); buttons are 3px rectangles; chips and tabs are pills.
- **Topographic lines:** `repeating-radial-gradient(ellipse …)` contour rings on dark bands (hero, PDP standard band).
- **Grain:** a soft-light dotted texture over imagery and dark bands.
- **Compass badge:** a circular pine seal ("Find your north") on the hero.
- Hover: cards lift 4–5px with a soft shadow and the image zooms 4–6%; the nav underline grows in orange. Entrance reveals are subtle, and reduced motion is respected.

## Page and section map
**Header group:** announcement (pine), header (mark and wordmark, uppercase nav, search/account/cart with an orange count).

**Home**
1. Hero (full-bleed image, left shade, topo and grain, pill badge, condensed title, text, orange and ghost CTAs, compass seal)
2. Gear by the mission (4 image tiles with bottom-left labels, "View all gear")
3. Best sellers (pill tabs by collection, cards with badge, wishlist, rating, title, price and orange Quick add)
4. Our responsibility (pine band, split image and sand panel, pine button)
5. Trail notes (3 article cards on sand)
6. Trusted on the trail (forest band, testimonial cards with avatar, name and place)
7. Newsletter (dark band, centered, field and orange button)
8. Footer (brand, Shop, Help, newsletter link, payment line)

**Product**
1. Breadcrumb
2. Gallery (soft stage, caption chip, thumbnail row)
3. Info: pill badge, share, serif title, rating, price, short description, highlights card, colour swatches, quantity with stock, Add to cart + Buy it now, reassurance, accordions
4. The backcountry standard (pine and topo, 4 features)
5. Reviews (summary card and review list, app slot)
6. Complete the kit (recommendations)
7. At a glance (spec tiles)
8. Field notes (split image and copy with feature chips)
9. Built with intention (copy and 3 sage tiles)
10. Find your basecamp (comparison table)
11. Field stories (4-image gallery with captions)
12. FAQ
13. Complete your camp (complementary products)
14. Newsletter band
15. Footer

**Collection**
1. Banner (image, shade, kicker, serif title, text, orange CTA)
2. Breadcrumb
3. Intro (kicker, title, description, category chips)
4. Toolbar (count, inline filter dropdowns, sort)
5. Grid of 4 (pill badge, wishlist, type, title, rating, price and stock, full-width pine Quick add)
6. In-grid promo banner
7. Shop by adventure (pine band, 3 image tiles)
8. Statement strip (sage)
9. Round out your kit
10. Newsletter (ember band, split)
11. Footer

## Canva issues fixed in the theme (not reproduced)
- **Product page gaps:** in Canva the accordions start after a large empty band below the buy box, while the left column
  sits blank under the gallery. In the theme the accordions sit directly under the buy box inside the info column, and the gallery is sticky.
- The review summary card stretches to the full height of the review list. In the theme it sizes to its content and becomes sticky.
- "Complete your camp" cards have uneven widths and image heights. In the theme they form a uniform grid with equal image ratios.
- "Built with intention" has a loose two-column alignment. In the theme the copy and tiles align on one baseline.

## Shopify data
Products, collections, menus, AJAX cart, predictive search, recommendations (related and complementary), Search & Discovery filters,
customer forms and the reviews metafields. Metafields used: `custom.subtitle`, `custom.badge`, `custom.highlights`, `custom.specs` (JSON or multiline text),
`custom.care`, `custom.included`, `custom.media_badge`, plus the standard `reviews.rating` / `reviews.rating_count`.

## Engineering approach
The commerce backbone (cart, product form, variants, facets, search, recommendations, accounts) is the store-tested code shared
with the studio's previous themes. All tokens, typography, color schemes, card styles and Trailhead sections are new.
