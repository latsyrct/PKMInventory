# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Crystal (single personal user), using her phone on the go — while shopping in stores or online, deciding what to wear, restocking household staples, or checking warranties and replacement dates.

## Product Purpose

Home Inventory (`PKMInventory`) is a personal household ledger for tracking clothes/bags, pantry/home staples, valuables/gadgets, and a wish list. Success means answering four daily questions in seconds on a phone:
- "Do I already own something like this?" (before buying)
- "What staples do I need to buy?" (and updating stock with one tap)
- "What pairs well with this piece?" (wardrobe color matching)
- "Which warranties end soon or need replacing?"

## Positioning

A zero-backend, single-file mobile web companion hosted on GitHub Pages (`latsyrct.github.io/PKMInventory`) whose source of truth is Crystal's private Obsidian vault (`latsyrct/PKM`), so every phone tap stays in sync with her plain-Markdown notes and Obsidian Bases views with no third-party database or vendor lock-in.

## Operating Context

- Used primarily one-handed on a mobile phone (quick taps, camera photo upload) alongside Obsidian on desktop/mobile.
- Reads and writes Markdown notes with YAML frontmatter in `latsyrct/PKM` (`03Areas/07_收纳库存/衣物包包`, `食品日用`, `贵重物品`) and JPEG photos in `97Attachments/Inventory` via a browser-stored fine-grained GitHub token.
- Dates follow Asia/Singapore time (`YYYY-MM-DD`); prices are in SGD.

## Capabilities and Constraints

- **Single static HTML file** (`index.html`) deployed on GitHub Pages — no backend, no build step, no external server.
- **Direct GitHub API sync** to `latsyrct/PKM` (`main` branch), with client-side photo resizing (~1600 px max) and SHA-based local caching.
- **Never delete notes**: retired/donated/sold/given/lost items and untracked staples (`status: stopped`) remain preserved in frontmatter.
- **Bilingual support**: English and 中文 item names, places, colours, and notes must work seamlessly across search, display, and color matching.
- **Four core tabs**: Wardrobe (with category filters, donate pile, and interactive 14-color matching guide), Staples (to-buy list, `have`/`low`/`out` or counted `qty`/`min`/`keep`, plus Manage mode to stop/resume tracking), Valuables (days used, cost per day, 60-day warranty & replace-by alerts, past items), and Wish (similar-owned check before buying, one-tap "Bought it").

## Evidence on Hand

- Live single-file web app at [index.html](index.html) and vault rules at `latsyrct/PKM/03Areas/07_收纳库存/README.md`.
- Real personal inventory data in `latsyrct/PKM`: 112 clothes, 49 bags/pouches, 6 wish items, staples, and valuables.

## Product Principles

- **Vault is truth:** Every change writes clean, human-readable Markdown frontmatter compatible with Obsidian Bases; never store proprietary state that breaks the vault.
- **One-tap phone speed:** Common actions (restock, mark low/out, stop tracking, check similar owned, upload photo) should take one or two taps with one hand.
- **Preserve, never erase:** Keep history via status/condition fields (`donate`, `sold`, `given`, `lost`, `stopped`) instead of deleting notes.
- **Zero-infrastructure durability:** Keep the app self-contained in static `index.html` with no server dependencies to maintain.
