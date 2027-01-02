# 🚀 Ultima Sync: Setup Guide

> New to Ultima? Start with the **[Complete Ultima Guide](ULTIMA_GUIDE.md)**.

Ultima keeps your CloudStream devices in sync in real time: bookmarks, resume watching, watch status, search history, extensions, repositories, app settings, profiles, and Ultima's own home setup.

Sync runs on **your own free Firebase Realtime Database**, so your data stays in your account. Setup takes about 5 minutes and only has to be done once; every device then just needs the database URL and the same **Sync Key**.

> ⚠️ **Your Sync Key is your password.** Anyone who knows it and your database URL can read and change your synced data. Use the **Generate Key** button (or a long, random key) and never share it publicly.

---

## ⚡ Quick start

**Create the database (once)**

1. Open the [Firebase Console](https://console.firebase.google.com/), click **Create a project**, and give it any name.
2. Go to **Build** → **Realtime Database** → **Create Database**, pick a nearby location, choose **Start in locked mode**, and click **Enable**.
3. Open the **Rules** tab, replace everything with the rules from [Step 3](#step-3-set-the-security-rules), and click **Publish**.
4. Open the **Data** tab and copy the database URL at the top.

**Connect your devices**

5. In CloudStream, go to **Settings** → **Extensions** → **Ultima** → **settings icon** → **App Settings Sync** → **Configure App Sync**.
6. Enter a device name, tap **Generate Key**, paste the URL, and tap **Save**.
7. On every other device, open the same screen and enter the **same Sync Key and URL** (don't generate a new key).

Need more detail? Follow the full steps below.

---

## 🔐 Set up your Firebase database

### Step 1: Create a Firebase project

1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Click **Create a project** (or **Add project**), enter a name such as `My-Cloudstream-Sync`, and click **Continue**.
3. *Optional*: turn off **Google Analytics** (not needed).
4. Click **Create project**, wait, then **Continue**.

### Step 2: Create a Realtime Database

1. In the sidebar, open **Build** → **Realtime Database**.
2. Click **Create Database**.
3. Pick a **location** close to you and click **Next**.
4. Choose **Start in locked mode** (you will set proper rules in the next step) and click **Enable**.

### Step 3: Set the security rules

Open the **Rules** tab, replace everything with the rules below, and click **Publish**:

```json
{
  "rules": {
    "sync": {
      "$syncKey": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

Why these rules:

- Each Sync Key gets its own folder (`/sync/<your key>/…`). Devices can read and write **only the folder whose key they know**.
- Nobody can list the database, so nobody can discover other keys.
- These rules also cover **Watch Party** (it stores rooms under `/sync/party/…`), so one database serves both.

> 💡 You can also copy these rules from inside the app: in **Configure App Sync**, tap the rules box and they are copied to your clipboard.

> ❌ Do **not** use `".read": true, ".write": true` at the top level (the old version of this guide did). That lets anyone download your whole database.

### Step 4: Copy your database URL

1. Open the **Data** tab.
2. Copy the URL at the top. Depending on the location you picked it looks like one of these:
   - `https://your-project-default-rtdb.firebaseio.com/` (United States)
   - `https://your-project-default-rtdb.europe-west1.firebasedatabase.app/`
   - `https://your-project-default-rtdb.asia-southeast1.firebasedatabase.app/`

Use the URL **exactly as Firebase shows it**. If you paste an older `…firebaseio.com` address for a database that lives in another region, Ultima detects Firebase's *"Database lives in a different region"* answer and switches to the correct address automatically.

### Step 5: Connect Ultima

1. **Settings** → **Extensions** → **Ultima** → **settings icon** → **App Settings Sync** → **Configure App Sync**.
2. Fill in:
   - **Device name**: something you recognise, e.g. `Living Room TV`.
   - **Sync Key**: tap **Generate Key** (recommended) or type your own long, random key.
   - **Firebase database URL**: paste the URL from Step 4 (required).
3. Tap **Save**. Ultima first **checks the connection**:
   - wrong or unreachable URL → it tells you, and nothing is saved;
   - *Permission denied* → publish the rules from Step 3;
   - old-style URL for a regional database → corrected automatically.
   When the check passes, the device registers and the first sync runs right away.
4. On every other device, enter the **same Sync Key and the same URL**.

> 💡 Watch Party uses the same database automatically when you haven't set a separate party server.

---

## ✅ What syncs

| Category | What's included |
|---|---|
| **Extensions** | Repositories, installed extensions, Ultima's enabled sections |
| **Bookmarks** | Watch status (watching, completed, …), favorites, subscriptions |
| **Resume Watching** | Continue-watching list, playback positions, watched markers, chosen season / episode / dub |
| **Search History** | Your searches |
| **Settings** | Player, subtitles, theme, layout, downloads and general app settings, plus Ultima's own setup (row names, layouts, smart rows, search and speed options) |

**Stays on each device:** see [What does NOT sync](#-what-does-not-sync) below for the full list.

**Profiles mirror too:** creating, renaming, re-imaging or deleting a CloudStream profile on one device applies everywhere, and each profile keeps its **own** bookmarks, resume list and per-profile settings on every device.

---

## 🚫 What does NOT sync

Sync is meant to carry **your library and your choices**, not anything tied to one device or one login. Some things are **never** synced, and a few more are **off by default**.

### Never synced (always stays on the device)

| What | Why / notes |
|---|---|
| **Account sign-ins**: AniList, MyAnimeList, Simkl, OpenSubtitles, SubDL (tokens, user info, cached lists) | Log in on each device. Tokens are never uploaded. |
| **Biometric lock** and other security keys | Tied to the device. |
| **Downloaded videos, the download queue and resume data** | Only the *list of what you watched* syncs; the video files are not copied. |
| **Download folders and backup folders** | Paths differ per device. |
| **Which home provider is selected**, home page choice, app layout, library sorting and open folder | Each device keeps its own home. (Ultima's *rows* sync; *which provider is home* does not.) |
| **Extensions installed from a local file (sideloaded `.cs3`)** | Only extensions that come from a **repository** sync. A sideloaded file has no source to download from on the other device. |
| **Extension files themselves** | The *list* of installed extensions and repositories syncs; other devices download the files from the repositories. A repository that is offline or removed means that extension cannot be installed there. |
| **Cloudflare passes, cookies and cached pages** (for example the ones saved by StreamPlay's *Cloudflare Checks*) | They are bound to one device and network; solve the check again on each device. |
| **Watch Party sessions** | Rooms are live and per device. |
| **Ultima per-device data**: section health statistics, cached rows, safety snapshots, install ID, sync bookkeeping, device name and device ID | Measured or created per device. |
| **App update information and one-time setup flags** | Per install. |

### Off by default (you can switch them on)

In **Configure App Sync**, under **Optional (off by default)**:

- **Extension settings**: settings that other extensions keep in their own files. **Restart the app after they arrive.** Even when on, files that look device-bound (cookies, sessions, caches, user agents, nonces, device IDs, timestamps) are skipped.
- **Logins and profile PINs**: lets login-like extension files and **profile PINs** sync. ⚠️ Anyone who has your Sync Key and database URL can read these. Account tokens listed above are *still* never synced.

### Good to know

- **Profiles:** each profile syncs its own bookmarks, resume list and settings. Use **Profiles to Sync** to leave a profile out.
- **Per-category control:** untick **B** (back up) or **R** (restore) for any category to keep it device-only, for example *Theme Settings* on a TV.
- **Deleting is shared:** removing a bookmark, resume entry or profile on one device removes it on the others (the *extension* and *repository* lists are the exception: they are never shrunk by a sync).
- **Your data is stored in your own Firebase database, readable by anyone who has your Sync Key and URL.** Keep the key private.

---

## ⚙️ Choosing what to sync

In **App Settings Sync**:

- **Backup this device**: upload this device's changes.
- **Restore on this device**: apply changes from your other devices.
- **Categories**: per category, tick **B** (back up) and/or **R** (restore). For example, untick **R** for *Theme Settings* on a TV to keep its own look.
- **Profiles to Sync** (shown when you have more than one profile): choose which profiles take part.

Changing these takes effect immediately; **Sync Now** forces a full merge at any time.

---

## ⏱️ How fast is it?

Measured on a live setup:

| What happens | Typical time |
|---|---|
| A change on this device reaches the cloud | ~1.5–3 s |
| A change from another device appears here | ~1–2 s after it is uploaded |
| **Send to device** prompt shows up on the target | a few seconds |
| Leaving the player saves your final position for other devices | ~1.5 s |

How it stays fast without wasting data:

- **Live connection.** Each device keeps one streaming connection to the database and reacts within about half a second of a change. Every update carries a fingerprint (hash), so a device skips updates it already has, including its own.
- **Watch progress during playback** is uploaded at most every **20 seconds** (positions change constantly), and **immediately** when you leave the player or switch apps. Any other change (a bookmark, a setting) is still uploaded right away.
- **Send to device** wakes the target through the same live connection instead of having devices poll for messages.
- **Safety net.** While the app is open, a full check runs every 5 minutes in case a live update was ever missed.

---

## 🛡️ Reliability

- **Nothing is overwritten.** A three-way merge (this device, the cloud, and the last state both agreed on) combines changes from all devices. Edits to different items all survive; two edits to the *same* item resolve newest-wins.
- **Deletions propagate.** Removing a bookmark, clearing a resume entry or deleting a profile on one device removes it everywhere.
- **Offline-safe.** Changes made offline are queued and uploaded when the connection returns, including after an app restart. A failed download is never treated as "the cloud is empty", so it can never wipe your data.
- **Joining with existing data.** A device that already has bookmarks, extensions or an Ultima setup merges them with the cloud on its first sync; lists (installed extensions, repositories, Ultima rows) are combined, never replaced.
- **Switching key or database is safe.** Changing the Sync Key or URL starts a fresh merge with the new target, so nothing is deleted because the new database doesn't have it yet.
- **Extensions.** Installing an extension on one device installs it on the others within seconds; uninstalling removes it everywhere. As a safety net, an update that would remove most of a device's extensions at once is ignored.
- **Safety snapshots.** Before applying cloud changes, Ultima keeps a local snapshot of the affected category. Restore one from **Local Safety Snapshots / Rollback** in the sync screen.
- **Automatic retry.** Failed uploads retry with increasing delays (up to a minute) instead of hammering the database.

---

## 📱 Devices

The **Devices** list in **App Settings Sync** shows every device on your Sync Key.

- **Send Media**: send a link to another device. It pops up there right away with **Open** / **Dismiss**.
- **Kick / Sign-Out**: remotely sign a device out of sync (for example a lost phone). It stops syncing and removes its credentials the next time it connects.
- Turning a device's switch off removes it from the list.

---

## 🎉 Bonus: Watch Party (watch together)

Ultima's **Watch Party** lets you and friends watch in sync with chat and reactions. It can use the **same Firebase database** you set up above (the rules in Step 3 already allow it).

Open it from **Ultima settings → Watch Party**, the floating party button, or the party button in the player.

👉 Full instructions: **[Watch Party Guide](WATCH_PARTY_GUIDE.md)**.

---

## 🧰 Troubleshooting

**The sync screen says "Firebase URL missing".**
Ultima no longer includes a built-in database. Open **Configure App Sync** and add your own database URL (see [Set up your Firebase database](#-set-up-your-firebase-database)).

**Nothing syncs and the log shows `HTTP 404` / "Database lives in a different region".**
Update Ultima; current versions switch to the correct regional address automatically.

**Changes do not show up on another device.**
- Check both devices use the **same Sync Key and the same database URL**. Keys are case-sensitive.
- Check **Restore on this device** is on for the receiving device, and **R** is ticked for that category.
- Tap **Sync Now** on both devices.

**"Permission denied" with your own database.**
Your rules are missing or wrong. Publish the rules from [Step 3](#step-3-set-the-security-rules) exactly.

**Extensions take a moment on a new device.**
Missing extensions download from their repositories in the background and load without restarting the app.

**Undo a bad sync.**
Use **Local Safety Snapshots / Rollback** in the sync screen.

**Stop syncing on a device.**
**Configure App Sync** → **Reset**. This removes the device from your sync network and clears its credentials. Your local data stays.
