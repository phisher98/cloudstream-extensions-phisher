# 🎉 Watch Party (Watch Together): Setup & User Guide

Watch movies, anime and series **in sync** with friends across phones, tablets and Android TV. Watch Party is built into **Ultima** (and also available as the standalone **WatchParty** extension) for CloudStream.

> ℹ️ Ultima and the standalone **WatchParty** extension share the same screens. In Ultima, the server defaults to your Ultima Sync database, so you usually don't need to enter it again.

---

## 🌟 Features

- 🔄 **Live playback sync**: play, pause and seek from the host reach everyone within moments, over a live Firebase connection.
- 🎬 **Follows the host**: when the host starts a title or switches episodes, guests load the same stream automatically (if they have that extension installed).
- 💬 **Chat and reactions**: chat with the room and send quick reactions (❤️ 😂 😮 😢 🔥 👏) that float across everyone's screen.
- ⠿ **Movable in-player bar**: drag the reaction/chat bar anywhere so it never covers subtitles or controls.
- 👑 **Host tools**: pass host, mute/unmute and kick members.
- 🔗 **One-tap invites**: invite links carry both the server URL and the room code (`URL#CODE`), so friends join without typing anything else.
- 📺 **Android TV**: full D-pad / remote navigation with focus highlights.

---

## 🛠️ Step 1: Firebase database (one-time)

Watch Party uses a free **Firebase Realtime Database**.

> 💡 Already set up **[Ultima Sync](ULTIMA_SYNC_SETUP.md)** with your own database? Use the **same database URL** here; the rules from that guide already allow Watch Party.

Otherwise:

1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a project (e.g. `My-Cloudstream-Party`).
2. Open **Build** → **Realtime Database** → **Create Database**, pick a location near you and choose **Start in locked mode**.
3. Open the **Rules** tab, paste the following and click **Publish**:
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
   Rooms are stored under `/sync/party/…`, so these rules allow Watch Party (and Ultima Sync) while preventing anyone from listing or downloading the whole database.
   > ❌ Avoid `".read": true, ".write": true` at the top level, which opens your entire database to anyone.
4. Open the **Data** tab and copy the database URL **exactly as shown**, for example:
   - `https://my-cloudstream-party-default-rtdb.firebaseio.com/`
   - `https://my-cloudstream-party-default-rtdb.europe-west1.firebasedatabase.app/`

---

## ⚙️ Step 2: Set up Watch Party in CloudStream

Open Watch Party from any of these:

- **Settings** → **Extensions** → **Ultima** → **settings icon** → **Watch Party** (or **WatchParty** → **settings icon** for the standalone extension)
- the floating **Party** button on the home screen (while you are in a party)
- the **Party** badge in the player (while you are in a party)

Then:

1. **Firebase server**: tap **Edit** and paste your database URL.
2. **Display name**: the name friends will see.

---

## 👥 Hosting a party

1. Open **Watch Party** and tap **Create new room**.
2. You get a **6-digit room code** (e.g. `482913`), shown on the room card.
3. Tap **Copy invite** for the full link (e.g. `https://your-db…firebaseio.com#482913`) or **Code** for just the number, and send it to your friends.
4. Start playing anything in CloudStream. Play, pause and seek are mirrored to everyone, and guests follow when you change episodes.

While hosting, the room screen shows:

- **Party chat**: opens the chat.
- **Now playing**: the title, episode, extension and a progress bar, plus **Jump to video** if you left the player.
- **In the room**: everyone with a green (watching) or grey (in the app) dot, and host controls (see below).
- **Leave party**.

---

## 🙋 Joining a party

1. Open **Watch Party**.
2. Paste the **invite link** (or type the **room code**) into **Room code or invite link**.
   - A full invite link sets the server for you, so you can skip Step 2's server setting.
   - Links in the form `CODE@URL` and `URL?party=CODE` also work.
3. Tap **Join**.
4. If the host is already watching, the same title opens for you and playback syncs. If you are missing the host's extension, you'll be told which one to install.

---

## 🎮 In the player

While you are in a party:

- **Party badge (top-right)**: shows the room and host. Tap it to open the party screen (invite, members, host tools, leave).
- **Reaction & chat bar**:
  - **⠿ handle**: drag the bar anywhere; its position is remembered.
  - **💬 Chat**: opens the party chat.
  - **Emoji buttons**: send a floating reaction to everyone.
- When you are not in a party, nothing is added to the player.

---

## 💬 Chat

- Messages show the sender's name (the host is marked 👑) and time; your own messages appear on the right.
- Tap a quick reaction or type a message and tap **Send**.
- If the host mutes you, a banner says so and sending is disabled.

---

## 👑 Host tools

In the party screen's **In the room** list, next to each member:

- **Mute / Unmute**: stop someone from chatting and reacting.
- **Host**: hand host control to that member.
- **Kick**: remove them from the room.

---

## 💡 Tips & requirements

1. **Same extension**: guests need the extension the host is watching on (e.g. StreamPlay). Otherwise they see *"Host started 'Title' on 'Extension'. Please install 'Extension'."*
2. **Staying in sync**: guests are kept within about ±2.5 seconds of the host; after buffering, the player catches up automatically.
3. **Leaving**: open the party screen and tap **Leave party**. If the host leaves the player, guests are notified.
4. **Privacy**: anyone with the room code and your database URL can join, so share invites only with people you trust and create a new room for each session.
