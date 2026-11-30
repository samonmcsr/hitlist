# Changelog

**English** | [日本語](CHANGELOG.ja.md)

Notable changes to Hitlist. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.7.0] - 2026-11-30

### Added

- Rate a map right after you play it (Like map, Like song, Not for me). Anything you skip waits on the Plays page.
- Your limits: the fastest streams, hardest jumps and highest ★ you've played cleanly, measured from your recorded plays and updated as you play
- Edge mixes just above your limits (streams, jumps, FC wall) and a much harder Reach mix
- The map selected in osu! now shows your FC chance, expected accuracy and pp. Hover it to see likely chokes and how it compares with your limits.

### Changed

- Limits now also use your osu! top 100 and plays from the last 24 hours, not just tosu recordings

## [0.6.1] - 2026-11-29

### Changed

- Newly Ranked, Loved and Qualified maps are fetched right away when Hitlist starts and whenever you open it
- Top Mixes now change daily (songs and the artists on each card, with at most 2 songs per artist)

## [0.6.0] - 2026-11-29

### Added

- English support (Settings → Language; defaults to your browser's language)
- Getting started for new users: pick songs you like and your usual ★, and your mixes are ready right away
- A page to open and view lists sent by friends
- osu!-style hit feedback when you play, like or add a map to osu!

### Changed

- Popups and menus are now solid surfaces with shadows instead of frosted glass
- Mixes show a placeholder track list while loading, and mixes you've opened appear instantly
- The MOD picker in My level is now grouped tiles
- Received lists now just open; save them to a playlist from the opened page
- Hover hints use app-styled tooltips and appear only when you pause on an item
- The add-friend notification now looks like other notifications

### Fixed

- “Other maps of this song” included different songs that only shared a title
- The storage limit dropdown in Settings didn't open
- Long titles in List preview and Now playing were cut off or showed stray text fragments

## [0.5.3] - 2026-11-29

### Added

- Changelog screen (Settings → Changelog)
- After an update, a notification that opens what's new

### Changed

- Automatic map collection now continues past My level (nearby ★ → Ranked/Loved at all ★ → Qualified/Pending/WIP → Graveyard, by popularity and evenly across ★ ranges)
- Newly Ranked, Loved and Qualified maps are fetched every 3 hours

## [0.5.2] - 2026-11-28

### Added

- Automatic updates from GitHub Releases
- Logging in to osu! adds your username and osu! friends automatically

### Changed

- Sharing now sends as soon as you pick a friend
- Connecting to osu! is now a single flow: paste the key, then log in
- Shares from mutual friends on osu! are now received too

## 0.5.1 - 2026-11-28

### Fixed

- Fixed maps and lists from friends arriving as osu! PMs but not showing up in Hitlist

## 0.5.0 - 2026-11-28

### Added

- Installer (exe) with shortcuts and uninstall from Windows “Apps”
- Multi screen: maps that suit everyone in the room, forecasts for the host's pick, and copyable !mp commands
- Share maps, mixes and picks (with mods) with friends, delivered to their Hitlist via osu! PM
- “From friends” in the Library
- Undo for deletes and removals
- Mapper style analysis, mappers with a similar style, and mixes of maps that feel like a mapper

### Changed

- Similar patterns now also weigh rhythm choices, object spread, circle/slider balance, transitions and slider shapes
- Finer-grained sound detection
- Cleaned up the right-click menu and merged sharing into “Share…”
- Right-clicking empty space shows the app menu and no longer selects text
- Close match mixes no longer give the stronger player mods they don't usually play
- Map status (Ranked, etc.) is always shown
- Failed loads now show the reason and a Retry button

### Fixed

- The cover briefly turned black when switching songs in List preview
- Difficulty names and BPM were cut off on the player screen
- Starting the app twice could stop both servers

## 0.4.0 - 2026-11-27

### Added

- Friends: ranks, recent plays, strong patterns and favorite artists
- Two-player mixes (Blend, Close match, Challenge)
- Yearly and Monthly recaps
- Per-map forecasts (FC chance, misses, accuracy, likely chokes)
- Set My level from an osu! username
- “Did you mean” in Search (handles Japanese vs. English names and more)
- Two kinds of ratings: Like song and Like map
- Warmup skill sets (including aim control and finger control)
- Qualified maps are shown
- Manual fixes for map tags

### Changed

- Search results are now grouped by mapset instead of difficulty
- Warmups are picked by your strengths and weaknesses in each skill set
- Genres and languages allow multiple selections
- Redesigned Home and cards

### Fixed

- Warmup picked the same maps every time

## 0.3.0 - 2026-11-26

### Added

- Distributable zip
- Mapper and artist pages (mixes of top works, discography)
- Alt, aim slop and deathstream tags
- pp gain mix, weakness mix and warmup
- Mixes similar to a chosen song, and Daily Mixes by sound
- New map alerts for followed mappers and artists
- tosu integration (play history, strong and weak patterns, recent results)
- Now playing screen (for a second monitor)
- Open the map selected in osu! song select
- Map preview (with customizable note look)

### Changed

- Maps you already have open directly instead of downloading again
- Player screen effects now sync to the map's note timing

## 0.2.0 - 2026-11-26

### Added

- Home, mixes and playlists
- Map details (similar patterns, similar sound, other maps of the same song)
- Type per difficulty (jump, stream, slider, tech, speed)
- One-click import into osu! (stable)
- Graveyard maps are shown

### Changed

- Renamed from ppRadar to Hitlist
- Redesigned to look like a music streaming app

## 0.1.0 - 2026-11-26

### Added

- List of newly Ranked maps with FC pp per accuracy
- Filters (including mapper and GDs)
- Jump and stream map detection
- Pending and WIP maps are shown
- Search results as images (picks)
- Previews and volume control

[0.7.0]: https://github.com/samonmcsr/hitlist/releases/tag/v0.7.0
[0.6.1]: https://github.com/samonmcsr/hitlist/releases/tag/v0.6.1
[0.6.0]: https://github.com/samonmcsr/hitlist/releases/tag/v0.6.0
[0.5.3]: https://github.com/samonmcsr/hitlist/releases/tag/v0.5.3
[0.5.2]: https://github.com/samonmcsr/hitlist/releases/tag/v0.5.2
