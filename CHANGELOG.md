# Changelog

## v2.5.0 — 2026-12-25
- New: Auto search. Hunter runs up to 46 everyday searches by itself (eight lists, from phones to home appliances, plus your own words) and collects the biggest discounts. It stops when Croma refuses, and says why.
- New: scan options: one-tap presets (Small buys, Biggest discounts, Wider search), discount, price and sort. They are in the scan dialog and on the first screen, for Top discounts, Auto search and Deep scan.
- A typed search now ignores the price filter as well as the minimum discount, unless you choose one for it in the scan dialog.
- The scan dialog keeps its place when you tap an option.
- The Scan button opens the scan options. Before, it started the last kind of scan at once.
- Fixed: Self-test showed no message. The search box is wider, so its hint is no longer cut off.

## v2.4.0 — 2026-12-25
- The sidebar is gone, so deals use the full width. Export, self-test and settings open in a pop-up from the new Tools button.

## v2.3.0 — 2026-12-24
- Fixed: typing a product in the search box now searches Croma for it. Press Enter or the new Search button. Before, the box only filtered products a scan had already loaded, so it found nothing on a fresh panel.
- Search results show every discount. The minimum-discount filter comes back when you change it or run a normal scan. If Croma's search returns nothing, Hunter checks every category for the words instead.
- The scan dialog's product box runs the same search, and an empty result says why (blocked, no location, no match).
- This store's bookmark contains the whole tool, so an installed bookmark has to be replaced with the one on the install page to get this version.

## Unreleased
- Panel has its own Croma look: dark theme by default, black header, teal accents, sharp corners. Light and dark themes both updated; features unchanged.
- Items Croma can't deliver to your pincode (no stores in `stockFlag`, shown on Croma as "Not available for your pincode") are now marked unavailable and hidden by default.
- Opening the panel starts a scan right away instead of showing the category picker; Scan rescans the saved categories, and categories are chosen from the menu.
- One filter bar above the results: Category, Brand, Price, Discount, Sort, "Available at my pincode", deal count and Reset. Spec chips, quick picks, Saved only and New only are removed; the sidebar is now a slide-out menu for pincode, Smart filter and tools.
- Best deals leads with the biggest rupee savings instead of ₹4 accessories at 99% off.
- Redesigned panel: clean white header and cards in the same style as the other deal tools, green discount badges, brand above the title, and smaller cards so 5 fit per row on a laptop.
- Filters made electronics-specific: Min discount and Price range are now one-tap pills (Any/30%+…70%+; Under ₹1,000 … Above ₹60k) instead of sliders.
- Results bar with Brand and Category dropdowns (with counts) on every tab, a deal count and Clear filters.
- Spec chips read from product titles (55 inch, 8GB RAM, 256GB, 1.5 Ton, 5G, 4K, OLED…) for one-tap filtering; the card shows the top specs too.
- Quick picks are now savings-based (Save ₹2,000+ / ₹5,000+ / ₹10,000+, Price drops, Lowest ever); price-only presets moved into Price range.
- Max price slider now covers electronics prices (stops from ₹500 to ₹2,00,000). It was capped at ₹2,000, so setting it hid almost every TV, phone and laptop.
- Preset chips are now shown above the results: Under ₹1,000, Under ₹10,000, 50% off or more, Save ₹5,000+, Price drops, Lowest ever. They were defined before but never rendered.
- Removed the grocery-style unit price (per kg / L / piece) label, sort and preset; it misread titles like "7 kg washing machine".
- Search also matches the brand.
- Stop scan now stops right away instead of finishing retry back-offs; repeated HTTP 429 is reported as rate-limited.
- Shopping list "Open all" also opens items added in an earlier session; the Hide toast points to Export › Unhide.

## v2.0.0 — 2026-11-08
- Fixed (2026-11-09): install button now reads “Croma Deals” instead of the generic “PriceDrop Hunter”, so the dragged bookmark is named after this store instead of colliding with every other tool.
- Fixed (2026-11-09): highest-discount items no longer vanish — a missing MRP falls back to the struck-through price (`wasPrice` / `strikeThroughPrice` / `oldPrice`) or the payload's own discount %, and `{min,max}` range / zero-value prices parse instead of ₹0. Previously these items computed 0% off and the Min-discount filter hid them. The Telegram bot no longer ends a scan early on a short page (only on the last item's discount).
- Fixed (2026-11-09): scheduled Telegram bot workflow added (`.github/workflows/telegram-bot.yml`, every 30 minutes 08:31–00:01 IST, dry run via workflow_dispatch, dedupe/price-history state cached at `data/state.json`, `CROMA_PINCODE` as a repository variable); `.env` and `data/` are now git-ignored so a local token or run state can't be committed. Docs corrected: install steps now name the **Croma Deals** button, the mobile loader is the full code (about 62 KB, was "about 380 characters" / "45 KB") because Croma blocks cross-site loading, the install-page mock products are electronics (was groceries), and the bot scans `bot/config.json`'s 8 categories (not the browser tool's 13).

- Fetch + parse rewritten: `api.croma.com` category search kept; `results` / `data.products` response shapes and `totalResults`/`pageSize` page counts now handled.
- Parser accepts price/MRP as `{value}` objects, numbers or formatted strings, and `plpImage`/`images[0]` image shapes; discount always recomputed from price vs MRP.
- Real stock signals: `stockLevelStatus` / `stockStatus` / `available` / `outOfStock` / "Currently Unavailable" text now mark items out of stock (previously every product was treated as available).
- Smart Filter mode added (sidebar, labelled): hides unavailable cards and auto-loads more on Croma listing pages, pausing while menus are used. Deals finder unchanged and still the default.
- User's discount selection preserved: the parser no longer drops below-minimum-discount items; filtering happens at render time.
- Blank-results fix: differently-shaped items no longer dropped; empty scans now explain why (pincode / Min discount / category).
- Minimal Telegram bot added in `bot/` (Node, no dependencies) using the same `api.croma.com` endpoint and pincode.
- Regression test `test-results-tab.js` added (12 sample products, including 3 out-of-stock signals, must parse and render as cards).
- UI shell (filters, saved items, price history, themes, CSV export) unchanged.
- Depth raised: 3 pages per category by default (was 2); parallel scan with progress; de-dupe across pages/categories by product id.
- Empty-state diagnostics: scans now report why 0 results (signed out, rate-limited, failed categories, empty categories, no pincode saved).
- Built-in self-test button (sidebar) runs the parser checks in-browser; the same checks run offline via `node test-results-tab.js`.
- JSON export added alongside CSV; multi-pincode support (comma-separated pincodes in the sidebar; first pincode with results wins per category).
