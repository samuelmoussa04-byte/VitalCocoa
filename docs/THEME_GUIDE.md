# VitalCocoa theme guide

How the theme in this repo is put together. For the current state and open items, see `docs/HANDOFF.md`. For the rules on what the site may say, see `CLAUDE.md`.

## Repo layout

| Path | What it is |
|---|---|
| `layout/theme.liquid` | Page shell. Adds `class="xmas"` to `<html>` when the Christmas look is on, and renders `snippets/icon-sprite.liquid` and `snippets/holiday-decor.liquid` |
| `templates/*.json` | Which sections each page shows, in order |
| `sections/*.liquid` | Page sections, each with its own `{% schema %}` |
| `snippets/*.liquid` | Shared pieces (buy box, icons, badges, footnote) |
| `assets/theme.css` | All styles in one file. Later rules win over earlier ones |
| `assets/theme.js` | Gallery thumbnails, buy box, cart drawer, sticky bar, email capture |
| `assets/*.jpg, *.webp, *.png` | Photos and logo. Product photos live in Shopify, and the copies here are only for reference or upload |
| `config/settings_schema.json` | Theme settings and their defaults. `settings_data.json` is `{}`, so the defaults are what's live |
| `content/product-description.html` | Product description text, for pasting into Shopify |
| `refrence/` | Old reference design (ignored by Shopify CLI) |
| `docs/` | Handoff, this guide, the original build brief (`VITALCOCOA_BUILD_PROMPT.md`) and `archive/` (outdated November docs) |

Shopify's GitHub integration only syncs the theme folders (`assets`, `config`, `layout`, `locales`, `sections`, `snippets`, `templates`), so `docs/` and the root `.md` files never reach the store.

## Pages and their sections

| Template | Sections, top to bottom |
|---|---|
| Home (`index.json`) | hero, trust-strip, review-photos, product-showcase, stats-row, the-dose, flavanol-guide, batch-lookup, how-it-works-steps, ritual-gallery, comparison-table (Health benefits), customer-reviews, guarantee, faq-accordion, email-capture |
| Product (`product.json`) | main-product (buy box), trust-strip, customer-reviews, problem-dutching, the-dose, flavanol-guide, how-it-works-steps, comparison-table, guarantee, faq-accordion |
| Ad landing (`product.landing.json`, open with `?view=landing`) | hero (button scrolls to the buy box), problem-dutching, flavanol-guide, the-dose, main-product, comparison-table, customer-reviews, guarantee, faq-accordion |
| Science, FAQ, About | science-page / faq-accordion / about-page, each followed by flavanol-guide |
| Batch results, Advertorial, Contact | batch-results / advertorial-body / main-contact |

## Key files

- `sections/hero.liquid`: hero photo and copy.
- `sections/trust-strip.liquid`: the scrolling strip under the hero. Certification items have the class `strip__cert` and an icon.
- `sections/main-product.liquid` renders `snippets/buy-box.liquid`, which holds the gallery (on phones, the main photo and the small photos under it both swipe sideways; the script in `assets/theme.js` keeps them in step), benefit list (`.buy__checks`), scam notice, tub choices, sale line, Add to cart, certification tiles and drawers. The tub count comes from the first word of each variant name ("1 Tub", "2 Tubs", "3 Tubs"), and 3 tubs gets the "BEST VALUE" flag.
- `snippets/cert-badges.liquid`: certification badges. `style: 'tiles'` is used in the buy box and guarantee section, and `style: 'seals'` makes the round seals in the footer.
- `snippets/launch-offer.liquid`: the sale line. It hides itself after `launch_last_day`, or once the price reaches `launch_later_price`.
- `snippets/review-list.liquid`: shows `customer_review` metaobjects that have `consent_on_file` set. Fields are display_name, quote, photo, rating, title, review_date, incentivized and original_brand (`original_brand` isn't shown yet).
- `snippets/fda-footnote.liquid`: the required FDA footnote. It belongs on every page that has a starred claim.
- `snippets/icon-sprite.liquid`: inline SVG icons, used as `<svg><use href="#i-NAME"/></svg>`. They're drawn on a 24 × 24 grid, stroke 1.7, `currentColor`. Available: check, x, truck, cancel, free, shield, bag, menu, cursor, person, star, lab, gmp, facility, bean, circulate, heartbeat, molecule, relax, nosugar, leaf, choc, mug, scoop, guarantee, lock.

## Theme settings (Shopify admin > Online Store > Customize > Theme settings)

- **VitalCocoa product facts:** `flavanol_mg` (600), `total_mg` (1200), `servings` (50), `caffeine_mg` (blank), `serving_directions`, `customer_proof`, `holiday_theme` (Christmas look), `sale_name`, `launch_last_day`, `launch_later_price` (3499 cents), `guarantee_days` (60), `guarantee_text`, `free_ship_threshold`, `shipping_time`, `ships_48h`.
- **Proof features:** `show_lab_results`, `natural_ingredients`, `non_alkalized_confirmed`, `nothing_artificial_confirmed`.
- **Certifications:** `cert_lab_tested`, `cert_gmp`, `cert_fda_registered`.
- **Email capture:** `exit_intent_enabled`, `mobile_capture_enabled`.

To change a fact everywhere, change its setting's default in `config/settings_schema.json`, or change it in the theme editor. Facts must match `CLAUDE.md`.

## CSS notes

- Christmas colors come from `:root.xmas { --accent: …; --accent-deep: …; }`. Anything that uses `var(--accent-deep)` turns green while the Christmas look is on.
- `.seal` is already used by another part of the page, so the footer certification seals use `.cert-seal`.
- `.checks svg` is shared by several sections. The buy box overrides only `.buy__checks svg`, so don't change the shared rule just to restyle one list.
- Breakpoints: 860 px (layouts stack to one column) and 600 px (phone sizes).
