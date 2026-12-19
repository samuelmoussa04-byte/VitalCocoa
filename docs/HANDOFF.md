# VitalCocoa handoff

Last updated 8 December 2026, at the end of a cloud Claude Code session (4 to 8 December). Read this first, then `CLAUDE.md` (the rules) and `docs/THEME_GUIDE.md` (how the theme is built).

## 1. Where everything is

| What | Where |
|---|---|
| Live store | https://vitalcocoa.store (Shopify store `sjwjsx-uv.myshopify.com`) |
| Repo | https://github.com/samuelmoussa04-byte/VitalCocoa |
| Live theme | "VitalCocoa/main", theme ID `190704550133`, connected to the `main` branch through Shopify's GitHub integration |
| Dev theme | ID `190635049205` (in `.theme-id.json`, for Shopify CLI) |
| Product | "VitalCocoa High-Flavanol Cocoa", handle `vitalcocoa`, product ID `16001122369781` |
| Variants (US prices, USD) | 1 Tub $29.99 (compare-at $34.99), 2 Tubs $54.99 (compare-at $69.99), 3 Tubs $74.99 (compare-at $99.99), set 18 Dec 2026 at the owner's request, in the variants and in the US price list. The page crosses out the compare-at prices. The Christmas automatic discounts expired 16 Dec and are not used now. Promo code JOLLY (20% off the 2 and 3 tub packs, for the email list) is not mentioned on the site. Inventory is not tracked |
| Markets | United States active. Canada is a draft. The store's base currency is CAD |
| Reusable template | Private repo `samuelmoussa04-byte/shopify-store-template`: this theme's layout with the brand taken out, plus `PLAYBOOK.md` (full setup instructions to paste into any chat) for building another single-product store |

**Pushing to `main` changes the live site within about a minute.** Shopify also commits theme editor changes back to `main`, so always pull before you start.

## 2. How to work on it

1. `git pull origin main`.
2. Make the change on a branch named `claude/<topic>`.
3. Preview it. The theme only renders inside Shopify, so either:
   - run `shopify theme dev --store sjwjsx-uv.myshopify.com` on your own computer (needs a Shopify CLI login), or
   - build a small HTML mock that links `assets/theme.css` and copies the section's markup, then screenshot it with Playwright at phone width (390 px) and desktop width (1280 px). Check both the Christmas colors (`<html class="xmas">`) and the regular colors.
4. Show the owner a screenshot. **Push to `main` only after the owner says yes.**
5. Merge the branch into `main`, push, then check the live theme picked it up (see section 6).
6. Commit messages say what shoppers will see, in plain words.

## 3. What is live now

- **Certifications.** "Third-party lab tested", "Made in a GMP-certified facility" and "Made in an FDA-registered facility". They appear in the scrolling strip under the hero, as tiles in the buy box and guarantee section, and as round seals in the footer. The lab-tested seal has a US flag at the owner's request. Each one has an on/off switch in Theme settings > Certifications. Never write "FDA approved".
- **Buy box benefit list.** The list sits above the tub choices, and each line has its own icon (cocoa bean, circulation, heart, molecule, waves, no sugar, leaf, chocolate bar, mug, scoop, shield). The small check marks under Add to cart are unchanged.
- **Servings.** 50 per tub (setting `servings`).
- **Phones: swipeable product photos.** On the product page, on screens up to 860 px wide, shoppers swipe the main product photo sideways to see the next one. The small photos under it sit in one row that also swipes, and they follow along. Tapping a small photo moves the main photo to it. Desktop still shows the 4 small photos in a grid. The home page doesn't show this row: the owner wants it on the product page only (8 Dec).
- **Product photos (in Shopify, not in git).** There are 5, in this order: the front (`vc3-front.jpg`, the main photo), the scoop (`vc3-scoop.jpg`), drinking from a mug (`vc3-kitchen-sip.jpg`), the back label (`vc2-back-fdareg.jpg`) and the Supplement Facts panel (`vitalcocoa-supplement-facts.jpg`, added 8 Dec at the owner's request; it's from the older photo set and its tub front prints "25 SERVINGS"). Another 19 photos sit unused in Shopify Files: the vc3, vc2 and vc sets, the oldest `vitalcocoa-*` photos, and the home page photo. The `vc-` and `vitalcocoa-` photos print "25 SERVINGS", so prefer vc2 or vc3. On 8 December the owner had two photos removed: the tub on a stone with beans (`vc3-beans.jpg`) and the woman holding the tub (`vc3-kitchen-hold.jpg`). Both are still in Shopify Files, and you can add them back with the `fileUpdate` mutation and `referencesToAdd`.
- **Christmas.** The Christmas look is on (`holiday_theme`). The sale is named "Christmas sale": 1 tub for $29.99 through 15 December, then $34.99 (`launch_last_day`, `launch_later_price`).
- **Shipping.** The site says "Shipping takes 7 to 14 days" and free US shipping.
- **Logo and browser tab icon** are in the header.
- **Health benefits** section is in the place of the old comparison table (file `sections/comparison-table.liquid`, editor name "Health benefits").
- **Reviews.** 16 `customer_review` entries, all with consent on file, are shown.
- **Orders.** 1 order so far (#1001, 7 December, paid). So checkout and payments work.

## 4. Open items for the owner

Most urgent first.

1. **Order #1001 is paid but not fulfilled.** Fulfill it. If it was the owner's own test purchase, refund or cancel it in Shopify admin.
2. **The sale ends 15 December.** The theme hides the sale line by itself after that day. The 2 and 3 tub discounts ended 16 December. On 18 December the owner chose to keep 1 tub at $29.99 and to sell 2 tubs at $54.99 and 3 tubs at $74.99, shown as discounts from $69.99 and $99.99 (compare-at prices).
3. **After the holidays,** turn off Theme settings > Christmas look and change or clear the sale name.
4. **Product photos conflict with `CLAUDE.md`.** Every tub photo shows "600MG(-)-EPICATECHIN" and "27 CALORIES" on the label, which the rules say never to state. The back-label photo text also names "Black Forest's Cocoa", which looks like an old brand name. The owner needs to decide whether to edit the photos.
5. **Two buy box claims aren't on the allowed list.** "Helps your body make nitric oxide*" and "Helps blood vessels relax*" are not among the allowed claims in `CLAUDE.md` section 5. Have them checked for compliance, or remove them.
6. **The customer count line says "Enjoyed by 50,000+ customers"** (setting `customer_proof`, shown in the hero and buy box). This store has 1 order, and the rules ban fake customer counts. Keep sales records that back the number, for example from the earlier brand, or clear the setting.
7. **Review records.** The 16 reviews are dated August to November 2026, before this store's first order. Keep proof that each one is a real customer who agreed to be quoted. If they came from the earlier brand, the `original_brand` field exists for that, but the theme doesn't show it yet.
8. **Canada market** is still a draft. Publish it once CAD prices and shipping are set.
9. **Label details still to confirm:** the serving directions (the label says 4 scoops per serving) and caffeine per serving (`caffeine_mg` is blank, so no caffeine line shows).
10. **Documents to keep on file:** supplier lab reports, the GMP certificate, the FDA facility registration and the ingredient list. These back up the certifications and "Made with only natural ingredients".

## 5. Log of the cloud session (4 to 8 December 2026)

| Date | Commit | Change |
|---|---|---|
| 4 Dec | `3f4210c` | Certification badges in the strip, buy box, guarantee and footer, plus a Certifications settings group |
| 4 Dec | `6c38762` | Footer certifications as round seal badges |
| 4 Dec | `9cac745` | US flag in the lab-tested seal |
| 4 Dec | `54e658c` | 50 servings per tub |
| 5 Dec | `4fb2638` | Benefit list moved back above the tub choices |
| 7 Dec | (owner's commits) | New product and landing photos, back-label photo, 1200 mg flavanols and flavonoids, natural ingredients line, review titles and stars, health benefits section, logo, shipping time, Christmas look |
| 8 Dec | `956a5d3` | Benefit icons in the buy box list |
| 8 Dec | `66f109a` | Product photo row under the hero photo on phones |
| 8 Dec | `b2cf51e` | Both merged into `main` and checked live |
| 8 Dec | `d312319`, `774dd75` | Photo row taken off the home page. On phones the product page's main photo and small photos swipe sideways. Live |
| 8 Dec | (Shopify admin) | Removed `vc3-beans.jpg` and `vc3-kitchen-hold.jpg` from the product |
| 8 Dec | (Shopify admin) | Added `vitalcocoa-supplement-facts.jpg` to the product as photo 5 |
| 8 Dec | this commit | Docs reorganized and this handoff written |

The session also made a draft back-of-tub photo with the badges, but it wasn't used. The owner's own `vc2-back-fdareg.jpg` is the one on the product.

## 6. Tools and access

- **Shopify Admin** goes through the Shopify connector (GraphQL). Reading worked well in the cloud session. Uploading files and downloading from `cdn.shopify.com` were blocked there. They may work in a local session, and if not, the owner can upload in Shopify admin > Content > Files.
- **Check that a push went live.** Compare the live theme's file checksums with the pushed files:

  ```graphql
  { theme(id: "gid://shopify/OnlineStoreTheme/190704550133") {
      files(filenames: ["sections/hero.liquid", "assets/theme.css"]) { nodes { filename updatedAt checksumMd5 } } } }
  ```

  ```bash
  git show origin/main:sections/hero.liquid | md5sum
  ```

- **Remove a photo from the product but keep the file:** `fileUpdate(files: [{ id: "<MediaImage gid>", referencesToRemove: ["gid://shopify/Product/16001122369781"] }])`. First check that no variant uses the photo.
- **GitHub:** the Claude GitHub App is installed on this repo.
