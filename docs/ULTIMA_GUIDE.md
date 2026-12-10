# ✨ Ultima: Complete Guide

**Ultima** turns CloudStream's home screen into one page that mixes rows from **all** your extensions, adds cross-source **smart rows**, searches every extension at once, keeps your devices in **sync**, and lets you **watch together** with friends.

- [Getting started](#-getting-started)
- [Building your home](#-building-your-home)
- [Smart rows](#-smart-rows)
- [Search](#-search)
- [Speed & reliability](#-speed--reliability)
- [Section Health](#-section-health)
- [Backup & Share Setup](#-backup--share-setup)
- [Sync across devices](#️-sync-across-devices)
- [Watch Party](#-watch-party)
- [Reset](#️-reset)
- [Troubleshooting](#-troubleshooting)

---

## 🚀 Getting started

1. Install **Ultima** and the extensions you want on your home screen (Ultima shows rows from extensions you already have; it does not contain sources of its own).
2. Open **Settings** → **Extensions** → **Ultima** → tap the **settings icon**.
3. Open **Configure Extensions** and tick the rows you want (see below).
4. Tap **✓ Save** (top-right) and select **Ultima** as your home provider in the home screen's provider picker.

The settings screen opens with a **summary card**: how many rows you have and from how many extensions, how many are healthy / slow / failing / auto-hidden, how many smart rows are on, and your sync status. It also warns when a row belongs to an extension that is not installed.

---

## 🧩 Building your home

### Configure Extensions

Every installed extension is listed with a **3/8**-style badge (rows on / rows available) and a coloured dot when one of its enabled rows is having trouble.

- **Search box**: filter by extension or row name.
- **Tap an extension** to expand its rows; tick a row to add it to your home.
- **All / None**: turn every row of an extension on or off in one tap.
- **⋯ next to a row**:
  - **Row title on home**: rename it (e.g. *"Latest"* → *"New Tamil Movies"*).
  - **Poster layout**: *Extension default*, *Portrait* or *Landscape*.
  - Shows the row's health: status, average load time, successes and failures, last error.

Changes are saved as you go. **✓ Save** applies them to the home screen.

When an extension adds new rows in an update, they appear here automatically (switched off). Rows an extension removed disappear. Rows of an extension that is temporarily not loaded are kept, so a slow start never wipes your setup.

### Reorder Sections

- **Tap a row**, then **tap where it should go**.
- **▲ / ▼** move one step, **⤒ / ⤓** jump to the top or bottom.
- Renamed rows show their new title with the extension name underneath.

### Row titles

By default rows are titled **"Extension: Row"** (e.g. *Tamilblasters: Home*). Turn this off in **Smart Home → Show extension name** to show just the row name. Rows you renamed always keep your title.

---

## 🔥 Smart rows

Smart rows are built from the rows already on your home, so they need **no extra network requests**. Turn them on in **Smart Home**:

| Row | What it shows |
|---|---|
| **Trending Everywhere** | Titles that appear on **several extensions at once**, ranked by how many have them (the most widespread first). Set the minimum number of extensions (2–5). |
| **Fresh Across Sources** | The newest items from every row named *Latest / Recent / New / Updated / Airing / …*, interleaved so each source gets its newest titles near the front. |
| **Surprise Me** | A random mix of everything on your home, different on every refresh. |

- **Smart rows first**: show them above or below your rows.
- Smart rows appear once you have at least two rows enabled.
- Tapping a card opens the title **in its own extension**, exactly as if you had opened it there.

---

## 🔎 Search

Ultima searches all chosen extensions at once and returns **one combined, ranked list**. Each result opens directly in its own extension, keeping its type, poster, quality and dub/sub badges.

In **Search** settings:

- **Same extensions as my home**: search every extension that has a row on your home, or switch it off and **pick extensions yourself** (with *Select all* / *Select none* and a filter box).
- **Best matches first**: exact titles first, then titles that start with your search, then partial matches. Shorter titles win ties, so *"Black Clover"* comes before *"Black Clover Season 2"*.
- **Tag results with their extension**: show `[Extension] Title`.
- **Max results per extension** (5–100).
- **Per-extension timeout** (3–60 s): slow extensions are skipped instead of delaying all results.
- **Extensions searched at once** (1–12).

---

## ⚡ Speed & reliability

In **Smart Home → Speed & reliability**:

- **Cache rows for (minutes)**: off by default; set it to make re-opening the home within that time instant (pull-to-refresh then shows cached rows until they expire). **Clear cached rows** forces a refresh.
- **Section timeout (seconds)**: one slow site can't hold the whole home screen hostage.
- **Show last good row when a site fails**: keeps the row with its previous items instead of dropping it.
- **Load one site at a time**: slower, but gentler on rate-limited sites and weak connections.
- **Auto-hide dead sections**: rows that fail several times in a row (2–10, your choice) are skipped and automatically retried after 6 hours.

How loading works behind the scenes:

- All rows load in parallel. When the home screen and the smart rows need the same row at the same moment, it is downloaded **once** and shared.
- A failing row never blanks the whole home screen; only that row is affected.
- If an extension updates its row internally, Ultima uses the live version automatically.

---

## 🩺 Section Health

**Section Health** lists every enabled row with:

- a status (**Healthy**, **Slow**, **Flaky**, **Failing**, or **hidden** when auto-hidden)
- average and last load time, number of items, successes and failures
- the last error, e.g. *"Timed out after 25s"* or *"No items returned"*

Actions:

- **Test all sections now**: loads every row fresh (4 at a time) with live progress, then reports how many failed.
- **Tap a failing row** to clear its record and give it another chance (this also un-hides it).
- **Reset all statistics**.

Health data is measured **per device** and is not synced.

---

## 📦 Backup & Share Setup

Your whole Ultima setup (enabled rows, order, custom names, layouts, smart rows, search and speed settings) as a small piece of text:

- **Copy setup to clipboard**: keep a backup anywhere.
- **Share setup**: send your home layout to a friend or another device.
- **Import from clipboard**: apply a copied setup (asks for confirmation). Rows from extensions you don't have yet are listed so you know what to install.

---

## ☁️ Sync across devices

Keep bookmarks, resume watching, watch status, search history, extensions, repositories, app settings, profiles **and your Ultima setup** in sync across all your devices in real time, using your own free Firebase database. Changes typically show up on your other devices within 1–4 seconds, without restarting the app.

👉 **[Ultima Sync: Setup Guide](ULTIMA_SYNC_SETUP.md)**

Not everything syncs: sign-ins, downloads, the selected home provider, sideloaded extensions and Cloudflare passes always stay on the device. See **[What does NOT sync](ULTIMA_SYNC_SETUP.md#-what-does-not-sync)**.

---

## 🎉 Watch Party

Watch with friends in sync, with chat, reactions and host controls. Open it from **Ultima settings → Watch Party**.

👉 **[Watch Party Guide](WATCH_PARTY_GUIDE.md)**

---

## 🗑️ Reset

**Ultima settings → Reset** removes all enabled rows and Ultima's settings (smart rows, search, speed), and clears cached rows and health statistics. Your bookmarks, history and extensions are not touched.

---

## 🧰 Troubleshooting

**Home says "Ultima has no sections yet".**
Open **Configure Extensions**, tick some rows, and tap **✓ Save**.

**A row is empty or missing.**
Check **Section Health**. If it's *Failing* or *hidden*, the site is likely down or has moved; tap it to retry later, or **Test all sections now**.

**The home screen is slow.**
Lower the **Section timeout**, turn on **Auto-hide dead sections**, or use **Section Health** to find slow rows and turn them off.

**Search misses an extension.**
In **Search** settings, either turn on **Same extensions as my home** and add a row from that extension, or pick it in the custom list.

**Old bookmarks from before an update don't open.**
Ultima opens them through the original extension. If that extension is no longer installed, reinstall it.
