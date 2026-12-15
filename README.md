# Twitch Chat Overlay

A customizable Twitch chat overlay for OBS. It is one HTML file you add as a Browser Source, plus a settings page where you change everything with clicks instead of code. It shows 7TV emotes, name paints and badges, and has walk-up sounds, a first-time chatter tag, channel point cards and more.

![Settings page](docs/settings-page.png)

## What you get

- **Walk-up sounds.** Give a viewer their own sound. It plays the first time they chat on your stream (or every time, with a cooldown).
- **First-time chatter tag.** A tag such as 🍔 BURGER ALERT appears on a viewer's very first message in your channel, with an optional sound.
- **Channel point redemption cards** through Streamer.bot.
- **7TV emotes, name paints and badges.**
- **Watch streak cards.**
- **Emote combo counter.** Repeated emotes stack into a ×12 style counter.
- **Role styles** for broadcaster, moderator, VIP, founder and subscriber.
- **7 theme presets:** neon, glass, retro, minimal, sunset, broadcast and cozy.
- **Text effects, outlines and frames, custom badges and titles.**
- **5 fonts built in** (Inter, Roboto, Montserrat, Nunito, Poppins), so they work offline.
- **Auto-save** of your settings to a file next to the overlay.

![Overlay with the neon theme](docs/overlay-neon.png)

## Setup

1. Download this repo (green **Code** button → **Download ZIP**, or use a release zip) and unzip it into a folder you will keep, for example `Documents\chat-overlay`.
2. Open `chat-overlay-settings.html` in Chrome, Edge, Opera GX or another Chromium browser.
3. Type your Twitch channel name on the **General** tab.
4. Click **Save settings** once and pick the folder from step 1. After that, every change saves itself to `overlay-settings.js` in that folder. If you already have an `overlay-settings.js` there, the page asks whether to load it.
   - Some browsers refuse folders like Desktop or Documents themselves. Use **Choose file…** and pick or create `overlay-settings.js`, or pick a subfolder.
5. In OBS, add a **Browser Source**, untick **Local file**, and paste the file address of `chat-overlay.html`. It looks like `file:///C:/Users/you/Documents/chat-overlay/chat-overlay.html`. Set the width and height to match the chat area you want.
6. Tick **Control audio via OBS** on that Browser Source if you use walk-up or first-time sounds.
7. Refresh the Browser Source whenever you change settings.

`overlay-settings.example.js` shows the file's shape. You normally never edit it, because the settings page writes it.

## Walk-up sounds

Open **Walk-up sounds** on the settings page and click **Add walk-up** for each viewer.

| Field | What it does |
| --- | --- |
| Twitch login | The viewer's login name, lowercase. |
| Sound file or link | A file name (put the file in the same folder as `chat-overlay.html`), a full path like `C:\Sounds\hello.mp3`, or a link. |
| Volume | Per-viewer volume, on top of the master volume. |
| Plays | **stream**: once per stream. **every**: every time they chat, with a cooldown (default 30 s). |

Other options on that page:

- **Master volume** and **Cut off after** (seconds). Long sounds are cut off after this many seconds, 6 by default.
- **Forget who played after** (hours). By default the "already played" list resets after 12 hours.
- **Test sound** plays the file so you can check it.

Tips:

- Sounds only play inside OBS if **Control audio via OBS** is ticked on the Browser Source.
- To make everyone's walk-up play again right now, add `&resetwalkups` to the overlay address once.
- Walk-up sounds read files from your own computer, so open the overlay from the file address, not from a website.

## First-time chatter sound

Twitch marks a viewer's first message in a channel. The overlay shows a tag on that message.

On the **First-time chatter** tab you can change the icon, text, colors and pulse animation. The **Sound (optional)** field takes a file name or full path, such as `burger.mp3`. It uses the same master volume and cut-off time as walk-up sounds. Leave it empty for a silent tag.

To test it, open the overlay with `?demo`. The demo includes a first-time chatter.

## Channel point redemptions (Streamer.bot)

Redemption cards come from Streamer.bot, so it must be running.

1. In Streamer.bot, go to **Servers/Clients → WebSocket Server** and click **Start Server**. Tick **Auto Start** so it starts with Streamer.bot.
2. The overlay looks at `127.0.0.1:8080` by default. If you changed the address, port or password in Streamer.bot, set the same values on the **Channel points** tab.
3. Pick the icon, card color and message text (`{user} redeemed {reward}`) and optionally hide some rewards by name.

Add `redeem=off` to the overlay address to turn the cards off.

## Handy address options

Add these to the Browser Source address after `chat-overlay.html`, starting with `?` and joining with `&`.

| Option | What it does |
| --- | --- |
| `demo` | Fake chat so you can preview your styling. |
| `debug` | Shows a status line (chat, 7TV and Streamer.bot connection). |
| `nosettings` | Ignores `overlay-settings.js`. |
| `theme=neon` | Applies a theme preset. |
| `size=30` | Font size. |
| `font=Poppins` | Font. |
| `7tv=off`, `streaks=off`, `redeem=off`, `sounds=off` | Turn a feature off. |
| `resetwalkups` | Clears the "already played" memory. |

Settings from the settings page are saved in `overlay-settings.js`. Address options win over the file.

## Notes

- Auto-save needs a Chromium-based browser (Chrome, Edge, Opera, Brave). Other browsers can still use **Export** and **Import**.
- Your settings file holds local file paths and your channel name. Don't commit your own `overlay-settings.js` if you fork this repo.
- Not affiliated with Twitch, 7TV or Streamer.bot.

## License

MIT, see `LICENSE`. Bundled fonts are under the SIL Open Font License 1.1.
