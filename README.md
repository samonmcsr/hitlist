# Hitlist

**English** | [日本語](README.ja.md)

A desktop app for finding osu! (standard) maps the way you find songs in a music streaming app. Windows only.

![Hitlist demo](media/demo.gif)

- Browse new maps and mixes while listening to previews
- Mixes built from patterns, sound and difficulty — for you, from what you like
- Practice mixes that match your strengths and weaknesses
- Compare with friends, share maps, and pick maps for multiplayer rooms
- Add any map to osu! (stable / lazer) in one click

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
- [tosu](https://github.com/tosuapp/tosu) (optional, for play tracking)

## Install

1. Download `Hitlist-<version>-win-x64.exe` from [Releases](https://github.com/samonmcsr/hitlist/releases/latest)
2. Run it

Hitlist installs to `%LOCALAPPDATA%\Programs\Hitlist` (no admin rights needed), adds shortcuts to the desktop and Start menu, and opens in your browser.

> [!TIP]
> The installer isn't code-signed, so Windows SmartScreen will warn you the first time. Click **More info** → **Run anyway**.

### Updates

New versions are downloaded from GitHub Releases automatically and applied the next time you start Hitlist. Your settings and data are kept.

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
| Multi | Maps that fit everyone in the room, `!mp` commands ready to copy |

The app is available in English and Japanese (Settings → Language).

## Data and network

- Map files and analysis results are stored in `%LOCALAPPDATA%\Programs\Hitlist\data`
- Storage has a limit (1 GB by default, adjustable); the oldest map files are removed first when it's full
- Likes and playlists are stored in your browser's local storage
- Hitlist only talks to the osu! API, map file sources (osu.ppy.sh and mirrors such as osu.direct), preview audio (b.ppy.sh) and GitHub (update checks)

## Troubleshooting

| Problem | Fix |
| --- | --- |
| A shared map doesn't show up in my friend's Hitlist | They also need to be logged in to osu! in Hitlist. It can take about a minute |
| pp differs from the official value | pp is calculated with [rosu-pp](https://github.com/MaxOhn/rosu-pp) and can differ right after an official pp update |
| Hitlist won't start or stops working | Errors are logged to `%LOCALAPPDATA%\Programs\Hitlist\data\error.log` |

## Changelog

See [CHANGELOG.md](CHANGELOG.md), or Settings → **Changelog** in the app.

## Built with

Node.js, Express, React, rosu-pp-js, Lucide. Licenses are listed in `LICENSES.txt` in the install folder.
