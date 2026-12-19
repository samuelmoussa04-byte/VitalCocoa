# VitalCocoa rules for every session

Store: sjwjsx-uv.myshopify.com. Pushing to `main` updates the live theme, so push to `main` only after the owner says yes. Sections 3 to 5 of the build brief (`docs/VITALCOCOA_BUILD_PROMPT.md`) follow.

Before starting work, read `docs/HANDOFF.md` (current state, open items, how to preview and verify) and `docs/THEME_GUIDE.md` (how the theme is built).

## 3. Product facts you may use (and nothing beyond these)

| Fact | Value | Notes |
|---|---|---|
| Product name | VitalCocoa High-Flavanol Cocoa | |
| Cocoa flavanols | 600 mg per serving | From the facts panel. Theme setting `flavanol_mg`, default 600 |
| Flavanols and flavonoids | 1200 mg per serving | Owner's choice, Dec 2026. Matches the tub front. Always call it "flavanols and flavonoids", never "cocoa flavanols". Setting `total_mg`, default 1200. Keep 600 mg for cocoa flavanol claims and the COSMOS comparison |
| Ingredients | "Made with only natural ingredients" | Owner's statement, Dec 2026. Setting `natural_ingredients`, default on. Supplier ingredient list still to be filed |
| Servings | About 50 per tub | Supplement Facts panel says "Servings Per Container About 50" (serving size 4 scoops); the tub front still prints "25 SERVINGS". Owner confirmed 50, Dec 2026. Setting `servings`, default 50 |
| Sugar | 0 g | On the tub |
| Serving directions | `{{SERVING_DIRECTIONS}}` | Label says 4 scoops per serving; owner must confirm. Default text: "Add one serving to 8–10 oz of hot or cold water, milk, coffee or a smoothie." |
| Caffeine | `{{CAFFEINE_MG}}` | Unknown. Hide any caffeine line while the setting is blank |
| Guarantee | 60 days, unopened tubs only | "If VitalCocoa isn't for you, send back any unopened tubs within 60 days for a full refund." |
| Holiday sale | "Christmas sale" | Same price and end date as before ($29.99 through December 15, then $34.99). Since 18 Dec 2026 (owner's decision) 1 tub stays at $29.99, 2 tubs are $54.99 and 3 tubs are $74.99, shown crossed out from $34.99, $69.99 and $99.99. Owner's statement (18 Dec 2026): $34.99 is the price customers paid in the previous store, and $29.99 has been the Christmas sale price since this store launched; keep the old store's sales records on file to back the crossed-out prices. Those are the variants' prices and compare-at prices (in the US price list too); the page crosses out the compare-at prices. The earlier automatic Christmas discounts expired 16 Dec, and the theme settings `sale_off_2` and `sale_off_3` are unused. Setting `sale_name`. Christmas look is setting `holiday_theme`; turn off after the holidays |
| Shipping time | "Shipping takes 7 to 14 days" | Owner's statement, Dec 2026. Setting `shipping_time`. Also in the Shopify shipping policy and the US checkout rate |
| Shipping speed | "Ships in 48 hours" | Only if setting `ships_48h` is on (default off) |
| Prices | `{{PRICE_1}}`, `{{PRICE_3}}`, `{{PRICE_6}}` | Pending. Pull real prices from product variants |
| Certifications | "Third-party lab tested", "Made in a GMP-certified facility", "Made in an FDA-registered facility" | Owner confirmed Dec 2026. Use only this wording, via `snippets/cert-badges.liquid` and the trust strip. Each has a toggle in Theme settings > Certifications (`cert_lab_tested`, `cert_gmp`, `cert_fda_registered`). The footer shows them as round SVG seals: never the FDA logo or the word "approved". The lab-tested seal shows a US flag at the owner's request (Dec 2026); still never write "made in USA" |

Owner's exception (Dec 2026): the back-label product photo keeps its "Made in the USA" badge. Do not add that claim anywhere else, and never show the "FDA Approved" badge.

Owner's exception (Dec 2026): (−)-epicatechin may be named as one of the flavanols in cocoa, in the ingredient cards (`sections/flavanol-guide.liquid`). Never give an amount for it until a supplier lab report confirms one.

Owner's statement (Dec 2026): 2 tubs was the best-selling pack in sales before the rebrand, so the 2-tub option carried a "Best seller" badge. Changed 15 Dec 2026 at the owner's request: the badge moved to 3 tubs as "Best-selling bundle · Best value". On this store so far, 3 tubs has 5 orders and 2 tubs has 3 (1 tub has 12, so don't shorten it to "Best seller").

**Never state:** calories (the tub conflicts with itself), an epicatechin amount, "1200 mg of cocoa flavanols", iron/fiber/%DV figures, "made in USA", "heavy metal free", "FDA approved" (the FDA does not approve supplements), or any other badge from the old label beyond the three certifications above.

---

## 4. Who we sell to and how we sound

**Buyers:**
1. **The Heart Watcher (main buyer).** 55–70, men and women. Their check-up numbers are creeping up. Has tried dark chocolate or regular cocoa. Feels a quiet worry and thinks most supplements are hype. Needs plain words, a reason past cocoa didn't help, and real numbers.
2. **The Label Reader.** 45–65, longevity-minded, listens to health podcasts. Reads every label closely. Notices any copy that doesn't match the tub, which is why the copy must match.
3. **The Cocoa Ritualist.** 40–65, leans female, often not a coffee drinker. Wants a warm, calm drink that's good for her and doesn't taste fake.

**Voice rules:**
- Plain everyday words at a 5th–7th grade reading level. Prefer short concrete words ("keeps", "shows", "drink") over Latin ones ("utilizes", "optimal").
- Write full natural sentences. No choppy fragments ("Pure. Tested. Proven.") and no "That's not X. That's Y." pairs.
- Use numbers instead of adjectives ("600 mg per serving" beats "powerful dose").
- Warm, never cute. No exclamation marks in body copy and no emojis.
- Never use: revolutionary, miracle, game-changer, superfood, detox, clinically proven, doctor recommended, #1, best.
- Never mock the buyer.
- Luxury comes from restraint: lots of white space, few words per screen, and gold used sparingly.

---

## 5. Compliance — hard limits (US dietary supplement, FDA/FTC)

**Allowed claims (each needs an asterisk and the footnote):**
- "Supports healthy blood flow and circulation.*"
- "Supports healthy blood vessel function.*"
- "600 mg of cocoa flavanols per serving."
- "More than the daily amount of cocoa flavanols used in COSMOS, the largest cocoa study ever run." Whenever COSMOS is mentioned, also say "VitalCocoa was not part of that study."

**Footnote:** render it on every page that has a starred claim, and in the footer:
"*These statements have not been evaluated by the Food and Drug Administration. This product is not intended to diagnose, treat, cure, or prevent any disease."
"Consult your doctor before use if you are pregnant, nursing, taking medication (especially blood thinners or blood pressure medication), or have a medical condition."

**Never:**
- Say it lowers blood pressure or cholesterol, or prevents heart disease, heart attack or stroke. Never say it treats, cures or reverses anything.
- Say "replace your medication" or compare it to medication.
- Say "clinically proven" or "doctor recommended" about VitalCocoa.
- Say "tested in COSMOS" or "COSMOS-approved."
- Make any timed promise ("results in 2 weeks", "in 120 minutes").
- Say "zero heavy metals" or "no heavy metals."
- Use fake countdowns, fake stock counts ("only 9 left"), fake reviews, fake ratings, fake customer counts or fake "as seen in" logos.
- Show review text that makes disease claims (blood pressure, cholesterol, medication) or presents unusual results as typical.

---

