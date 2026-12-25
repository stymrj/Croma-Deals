# PriceDrop Hunter for Croma — v2

Scans the Croma categories you pick, sorted by discount, and shows the biggest price cuts. It runs in your own browser as a bookmarklet or userscript. Nothing is uploaded and there is no account.

**Live page:** https://satyamraj.in/Croma-Deals/

## What's new in v2

- **New design + electronics filters:** a clean panel in the same style as the other deal tools. Min discount and Price range are one-tap pills (Under ₹1,000 · ₹1k–₹5k · ₹5k–₹15k · ₹15k–₹30k · ₹30k–₹60k · Above ₹60k), the results bar has Brand and Category dropdowns with counts, and spec chips read from titles (55 inch, 8GB RAM, 256GB, 1.5 Ton, 5G, 4K…) narrow results in one tap.
- **Fetch + parse rewritten (v2):** still uses Croma's own search API (`api.croma.com/searchservices/v1/category/<id>?currentPage=<n>&query=:discount-desc&fields=FULL&channel=WEB&channelCode=<pincode>`), but now also reads `results` / `data.products` response shapes and derives page count from `totalResults`/`pageSize` when `totalPages` is missing.
- **Parser accepts every product shape:** price/MRP as `{value}` objects, plain numbers or formatted strings (`"₹35,999"`), `plpImage` (relative or absolute) or `images[0]`, `url` or `productUrl`. Discount is always recomputed from price vs MRP.
- **Highest-discount fix:** items at the deepest discounts no longer vanish — a missing MRP now falls back to the struck-through price (`wasPrice` / `strikeThroughPrice` / `oldPrice`) or the payload's own discount %, `{min,max}` range prices and `{value: 0, formattedValue}` prices now parse instead of reading as ₹0, and low-stock/clearance items stay visible (only genuinely out-of-stock items are hidden by In-stock-only).
- **Real stock signals (v2):** products are no longer all treated as available. `stockLevelStatus`, `stockStatus`, `available`/`outOfStock` flags and "Currently Unavailable" text now mark items out of stock, and the In-stock-only filter actually filters.
- **Smart Filter mode (new):** a labelled mode in Tools — "Hide unavailable + auto-load more". On the Croma listing page it hides cards marked unavailable and keeps clicking Load More as you scroll, pausing for 1 second after any mouse move so the Sort menu is not interrupted. Toggle it in Tools or via `window.__CRM__.smartFilter()`; a green badge shows while it runs. The deals finder is unchanged and still the default.
- **Your discount selection is preserved:** items are no longer dropped in the parser for being below the minimum discount — that filter only applies when rendering.
- **Blank-results fix:** the parser no longer drops number/string-priced or differently-shaped items, and an empty scan now says why (check pincode / lower Min discount / try another category) instead of showing a bare "0 products".
- **Telegram bot (new, `bot/`):** minimal Node bot using the same `api.croma.com` endpoint with your pincode from `.env`. See Bot setup below.
- **Regression test:** `node test-results-tab.js` checks 12 sample products (including 3 out-of-stock signals) all parse and render as cards (see Testing).
- **Bookmark name fixed:** the install button now reads **Croma Deals** instead of the generic “PriceDrop Hunter”, so the bookmark you drag to your bookmarks bar is named after this store.

## Why v2 is stronger

- **Reliability:** `api.croma.com` search + retries with exponential backoff, and empty-state diagnostics that say *why* a scan returned nothing (signed out, rate-limited, failed categories, empty categories, no pincode saved). A built-in self-test (Tools → Self-test) runs the parser on inline samples in your browser, no network needed.
- **Depth:** 3 pages per category by default (was 2), 3 parallel category workers with progress, and de-dupe across pages and categories by product id.
- **Power features the baseline lacks:** lowest-ever + price-drop labels and Telegram alerts, saved-item price tracking with a sparkline, a cross-category "Biggest discounts" row, one-tap price bands, spec chips and savings quick picks, multi-word search (title, brand or category), multi-pincode support (comma-separated pincodes in Tools — first pincode with results wins per category), Smart Filter mode (hide unavailable + continuous scroll), and CSV + JSON export.
- **Bot:** scheduled Telegram bot with a price-history state file (dedupe + price-drop + restock alerts, 30-day pruning), not just a latest-deals list.

## Features

- Asks which categories to scan, then shows the biggest discounts first
- Best deals of each category in one swipeable row, with See all
- Ranks by percent off and rupees saved together
- Labels products that are new, cheaper than last time, or at their lowest price ever
- Price history sparkline on every product you have seen before
- Saved items strip showing how much each one dropped since you saved it
- One filter bar: Category and Brand (with counts), Price band, minimum Discount, Sort and "Available at my pincode", plus Reset
- A setup checklist on first open
- Auto search: runs everyday searches and your own words by itself, biggest discounts first
- Scan presets, discount, price and sort for every scan
- Product search: type a product or brand and press Enter to search Croma itself, at any discount. Commas separate products (`air fryer, mixer`)
- Filters: search (title, brand, category), category, maximum price (up to ₹2,00,000), minimum discount, stock, saved items
- In-stock-only is on by default; turn it off to see out-of-stock items, labelled as such
- Built-in self-test (Tools → Self-test) checks the parser on samples, no network needed
- Empty-scan diagnostics say why nothing matched (signed out, rate-limited, failed categories, no pincode saved)
- Shopping list with quantities, total and total savings
- CSV export and copy-to-share text
- Grid and list views, light and dark themes, keyboard shortcuts
- Settings, saved items and price history stay in your browser
- **Smart Filter mode (v2):** hide unavailable items + continuous scroll on Croma listing pages

## Install

![Install walkthrough](https://satyamraj.in/PriceDrop-Hunter/media/install-demo.gif)

[Watch the walkthrough video (MP4)](https://satyamraj.in/PriceDrop-Hunter/media/install-demo.mp4)

**Bookmarklet (desktop).** Run `node build.js`, open `index.html`, and drag the **Croma Deals** button to your bookmarks bar. Open croma.com and click the bookmark.

**Bookmarklet (mobile).** On the install page, tap **Copy mobile loader**. Croma blocks loading code from other sites, so this copies the full code (about 62 KB) instead of a short loader — paste it as a bookmark address. It works in Chrome on Android; if your phone cuts it short, use the userscript. The full bookmarklet (about 62 KB, no network needed) is in `dist/bookmarklet.txt`.

**Userscript.** Install `dist/croma-deals.user.js` in Tampermonkey or Violentmonkey. A small Deals button appears on every croma.com page.

## Use

Open the panel and it scans right away. Press **Scan** for Top discounts, Auto search or a Deep scan of the categories you pick, with your own discount, price and sort. Browse Best deals / All deals / Saved. Heart a deal to save it, Add to list to build a shopping list, and narrow results with the filter bar above the results. Open **Tools** to change pincode, turn on Smart filter, export, or run **Self-test** to check the parser without scanning.
 Smart Filter mode (Croma only): open a Croma category/search page, open Hunter, and switch on "Hide unavailable + auto-load more" in Tools — unavailable cards disappear and more results keep loading as you scroll.

## Keyboard shortcuts

`/` search, `S` scan or stop, `Esc` close.

## Telegram alerts

Hunter can send new deals, price drops and cheaper saved items to your Telegram.

1. In Telegram, open `@BotFather`, send `/newbot`, and copy the bot token.
2. Open your new bot and press **Start**.
3. Get your chat ID from `@userinfobot`, or open `https://api.telegram.org/bot<token>/getUpdates` and copy `chat.id`.
4. On the store, open Hunter, press **Telegram** in the top bar, paste the token and chat ID, press **Send test**, then switch alerts on.

Each deal is sent once, and again only if its price drops further. Use the userscript for alerts: some shops block bookmarklets from calling Telegram, while the userscript sends through `GM_xmlhttpRequest`. The token is stored only in your browser.

## Bot setup (Telegram alerts, v2)

A minimal scheduled Node bot lives in `bot/` (no dependencies, Node 18+). It scans the categories in `bot/config.json` (8 categories, 60% off by default, 2 pages per category) with the same `api.croma.com` endpoint and your pincode, and sends new deals, price drops and restocks to Telegram. The schedule runs on GitHub Actions — see Telegram bot (GitHub Actions) below. It does not include Smart Filter mode (that only makes sense in a browser).

```bash
cp .env.example .env   # fill in TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID, CROMA_PINCODE
node bot/run.js --dry-run   # prints what would be sent, sends nothing
node bot/run.js             # live run
```

Get the token from `@BotFather` (`/newbot`) and the chat ID from `@userinfobot`. The bot needs your own token — nothing is pre-configured. State is kept in `data/state.json` (created on first run).

## Telegram bot (GitHub Actions)

Hunter can also run on its own, without a browser, on GitHub Actions. Every 30 minutes (08:31–00:01 IST) it scans Croma, compares with the previous run (kept in `data/state.json`), and sends what changed to Telegram: a morning catalogue, new deals, price drops, and back-in-stock items. Identical prices are not re-sent.

1. Fork [github.com/stymrj/Croma-Deals](https://github.com/stymrj/Croma-Deals).
2. Create a bot with `@BotFather` (`TELEGRAM_BOT_TOKEN`) and get your chat ID from `@userinfobot` (`TELEGRAM_CHAT_ID`).
3. In your fork, add those two as **Secrets**, set the **Variable** `CROMA_PINCODE` (optional; default `400049`), and set the **Variable** `BOT_ENABLED` = `true`.
4. In **Actions**, enable workflows, run **Telegram deal alerts** with **Print the messages instead of sending them** ticked to preview, then run it again for real.

Optional variables: `MIN_DISCOUNT` (default 60), `THRESHOLDS` (e.g. `c10=50,c997=55`), `GROUPS` (e.g. `c997,c10,c20`), `PAGES` (1–5, default 2), `DIGEST_HOUR_IST` (default 9), `MAX_WORKERS` (default 3), `MAX_ALERTS` (default 40), `RUNNER` (`self-hosted` if GitHub's IPs get blocked). Groups and thresholds live in `bot/config.json`.

Local run: `cp .env.example .env`, then `node bot/run.js --dry-run` (prints, sends nothing) or `node bot/run.js`. Node 18+, no `npm install` needed.

## How it gets data

Uses Croma's own search API with the pincode Croma saved for you, sorted by discount. Smart Filter mode (see below) works separately on the listing page's own DOM.

## Troubleshooting

- **Blank results / "No deals found":** read the "No deals found — here is why" message — it names the cause. Check your pincode is set on croma.com (Hunter shows it in the menu), lower Min discount, or try another category. The API is undocumented and can change.
- **Rate-limited:** the store throttled the scan ("Rate-limited by the store") — wait a few minutes before scanning again. The bot retries 429/503 responses, then stops that run.
- **Everything looks out of stock:** Smart Filter hides unavailable cards on the listing page; in the deals finder, turn off "In stock only" to see them.
- **Smart Filter does nothing:** it only runs on a Croma listing/search page (not inside the Hunter panel). Open a category page, then start it from Tools. If Croma changed its page markup (product list id / Load More button), it will need updating — see `smartFilterTick` in `src/deals.js`.
- **Login / location:** set your pincode on croma.com first; Hunter reads the one Croma saved for you (default 400049 if none is saved).
- **Bot sends nothing on schedule:** scheduled runs start only after the repository variable `BOT_ENABLED` is `true`. A manual run from Actions always runs — tick the dry-run box to preview without sending.
- **Bot logs "TELEGRAM_BOT_TOKEN or TELEGRAM_CHAT_ID is not set":** add both as repository Secrets (Settings → Secrets and variables → Actions).
- **Bot fails with "Croma refused the request (HTTP 403)":** Croma blocked the request for that run; the run stops and exits non-zero if nothing was found, and the next scheduled run retries. If it keeps happening, run the bot on a self-hosted runner (`RUNNER` variable) or locally.

## Testing

```bash
node --check src/deals.js
node --check bot/platform.js bot/core.js bot/run.js
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/telegram-bot.yml'))"   # workflow parses
node test-results-tab.js   # regression test: sample payload -> parser -> cards
node test-toast-render.js  # regression test: toasts (e.g. Self-test result) survive re-render
node test-filters.js       # regression test: price bands, discount pills, spec/brand filters, Stop / rate limit
node build.js              # rebuild dist/ and index.html
```

The regression test uses only the sample payload in `fixtures/sample-api.json` — it proves fetched items render as cards, it does not prove the live Croma API still returns that shape. Live API behaviour still needs a manual browser test on croma.com (see Limitations).

## Limitations

- Croma can change its internal APIs or page markup at any time; the parser reads responses loosely to survive small changes, but a big change can still break scans until the parser is updated.
- Croma blocks pages from loading code or calling Telegram from other sites. Use the full bookmarklet (not the mobile loader), and the userscript for Telegram alerts.
- Stock is read from the API payload; when the payload says nothing about stock, a product is treated as available.
- Live platform APIs could not be fully verified from the machine that built v2 — run a scan in your own browser before relying on it.

## Project layout

```
src/deals.js         the app (one file, no dependencies)
src/index.tpl.html   install page template
build.js             builds dist/ and index.html
bot/                 Telegram bot (Node, no dependencies)
.github/workflows/   telegram-bot.yml (every 30 minutes, 08:31–00:01 IST)
.env.example         settings for local bot runs
test-results-tab.js  regression test: sample payload -> parser -> cards
test-toast-render.js regression test: toast survives render()
test-filters.js      regression test: filters, presets, scan Stop
fixtures/sample-api.json
favicon.svg
```

Run `node build.js` after any change.

## License

MIT — see `LICENSE`.

---

Made with ♥ by [Satyam Raj](https://www.linkedin.com/in/satyamraj1)
