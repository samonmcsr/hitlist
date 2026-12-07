# Hitlist

**English** | [日本語](README.ja.md)

A desktop app for finding osu! (standard) maps the way you find songs in a music streaming app. Windows only.

![Hitlist demo](media/demo.gif)

- Browse new maps and mixes while listening to previews
- Mixes built from patterns, sound and difficulty — for you, from what you like
- Practice mixes that match your strengths and weaknesses
- Compare with friends, share maps, and pick maps for multiplayer rooms
- Add any map to osu! (stable / lazer) in one click
- Find maps for the songs in your Spotify, YouTube or Apple Music playlists
- Use it from your phone: browse, preview, send maps to your PC, a full-screen pp counter and an osu! remote
- Show the map you're playing in your Discord status

> [!NOTE]
> Hitlist is an unofficial fan-made app. It is not affiliated with osu! or ppy Pty Ltd.

| Home | Map page |
| --- | --- |
| ![Home](media/home.png) | ![Map page](media/map.png) |
| **Mix** | **Search** |
| ![Mix](media/mix.png) | ![Search](media/search.png) |

## Requirements

- Windows 10 / 11 (64-bit)
- osu! stable or lazer (to add maps)
- [tosu](https://github.com/tosuapp/tosu) (optional, for play tracking, the phone pp counter and the Discord status)

## Install

1. Download `Hitlist-<version>-win-x64.exe` from [Releases](https://github.com/samonmcsr/hitlist/releases/latest) (the `.sig` file next to it is only for automatic updates; you don't need it)
2. Run it

Hitlist installs to `%LOCALAPPDATA%\Programs\Hitlist` (no admin rights needed), adds shortcuts to the desktop and Start menu, and opens in your browser.

> [!TIP]
> The installer isn't code-signed, so Windows SmartScreen will warn you the first time. Click **More info** → **Run anyway**.

### Updates

New versions are downloaded from GitHub Releases automatically and applied the next time you start Hitlist. Your settings and data are kept. Downloaded files are only run after their publisher signature (Ed25519) has been verified.

### Uninstall

Settings → Apps → Hitlist → Uninstall. You can choose whether to keep your data.

## Connecting your osu! account

Search, previews and pp work without an account. Mixes, recommendations, friends and sharing need an osu! OAuth application:

1. In Hitlist, open Settings → **Connect** → **Open osu! settings**
2. Under **OAuth** in your osu! account settings, create a new application with the name and Application Callback URL shown in Hitlist
3. Paste the Client ID and Client Secret into Hitlist and click **Connect and log in**

Your keys are stored only in `data\config.json` on your PC and are sent nowhere but osu!.

> [!IMPORTANT]
> osu!'s API only lets you send and read PMs (used for sharing with friends) with an application you created yourself.

## Features

| Feature | What it does |
| --- | --- |
| Home | New maps at your level, mixes by pattern and sound, Daily Mixes |
| Search | Keywords, type (jump / stream / hybrid), tags (tech, alt, aim slop…), ★, BPM, length, genre, language. Suggests what you probably meant |
| Similar patterns | Finds maps with similar rhythm, object spacing, slider use and shapes |
| Mappers | Mapping style analysis, mappers with a similar style, maps that feel like a given mapper |
| Practice | pp mixes, weakness mixes, warmups, and a forecast for each map (FC chance, likely chokes) |
| Play tracking | Records plays through tosu for strength/weakness analysis and yearly/monthly recaps |
| Friends | Their strong patterns and favorite artists, two-player mixes, and sharing maps and lists via osu! PM |
| Multi | A console for osu! multiplayer rooms: make a room, change maps and mods, start and abort, invite and pass host, chat, and results. An auto-advancing Up next queue and maps that fit everyone (osu! stable; needs your osu! IRC password) |
| Previews | Play Next / Play Last, repeat one or all, and beat-matched transitions between songs |
| Library | Playlists, smart playlists (saved Search filters that refresh every time you open them), and pinning items to the top of the sidebar |
| Leaderboards | Global and friend rankings for each difficulty on the map page, with your best score, rank and the grade you got on every difficulty |
| Replays | Full playback of stable replays with the song (speed, frame stepping, section looping, judgement marks, difficulty graph, live pp and UR). Overlay an earlier play to compare, or drop any .osr to watch other players. Plus a diagnosis of your timing and aim habits |
| Open from the osu! site | A bookmarks-bar button that opens the beatmap page you are viewing on the osu! site in Hitlist |
| Import from a music app | Paste the URL of a public Spotify, YouTube or Apple Music playlist (or album), or a list of song names, and Hitlist finds a map for each song and builds a playlist. No login needed |
| Phone | Open Hitlist on a phone on the same Wi-Fi: home shelves, search with filters, map / mapper / artist pages, previews that show in the lock screen, likes and playlists, and opening a difficulty in osu! on your PC. Turn the phone sideways for a full-screen pp counter. An optional remote sends song select, start, back, retry, skip, volume and mod keys to osu! |
| Discord status | Shows the song, difficulty and cover of the map you're playing as your Discord activity (needs tosu). No login or webhook |

## Using Hitlist from your phone

1. Settings → **Use from your phone** → turn it on
2. Scan the QR code with your phone (it must be on the same Wi-Fi), and allow Hitlist on private networks if Windows asks
3. Optional: add the page to your home screen to open it like an app

The phone entrance is off by default and runs on its own port. The address contains a secret, only devices on your home network are accepted, and it turns itself off if nothing connects for a day. Controlling osu! from the phone is a separate switch; it can only send a fixed set of keys, and only while osu! is the front window.

The app is available in English and Japanese (Settings → Language).

## Data and network

- Map files and analysis results are stored in `%LOCALAPPDATA%\Programs\Hitlist\data`
- Storage has a limit (1 GB by default, adjustable); the oldest map files are removed first when it's full
- Likes and playlists are stored in your browser's local storage
- Hitlist only talks to the osu! API, map file sources (osu.ppy.sh and mirrors such as osu.direct), preview audio (b.ppy.sh), GitHub (update checks) and Google Fonts
- Only when you use "Import from a music app", Hitlist reads the public page of the playlist you pasted (Spotify, YouTube or Apple Music). Nothing but the playlist ID is sent
- Only when you use the multiplayer room controls, Hitlist connects to osu! IRC (irc.ppy.sh). The IRC password is stored only in `data\irc.json`
- The Hitlist server only accepts connections from this PC (127.0.0.1), and rejects requests from other websites and being embedded in them
- The Discord status talks to the Discord app on the same PC through its local connection; nothing is posted to any channel
- The phone page is served from your PC to your home network only, and only while it is turned on

## Troubleshooting

| Problem | Fix |
| --- | --- |
| A shared map doesn't show up in my friend's Hitlist | They also need to be logged in to osu! in Hitlist. It can take about a minute |
| pp differs from the official value | pp is calculated with [rosu-pp](https://github.com/MaxOhn/rosu-pp) and can differ right after an official pp update |
| The phone can't open the address | Check that the phone is on the same Wi-Fi and that Windows Firewall allows Hitlist on private networks |
| Nothing shows in Discord | Discord and tosu both need to be running on the PC, and "Share my activity" must be on in Discord |
| Hitlist won't start or stops working | Errors are logged to `%LOCALAPPDATA%\Programs\Hitlist\data\error.log` |

## Changelog

See [CHANGELOG.md](CHANGELOG.md), or Settings → **Changelog** in the app.

## Built with

Node.js, Express, React, rosu-pp-js, Lucide. Licenses are listed in `LICENSES.txt` in the install folder.
