# Changelog

**English** | [日本語](CHANGELOG.ja.md)

Notable changes to Hitlist. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.2.0] - 2026-12-15

### Added

- Daily challenge: Home shows one map a day. Everyone in the same difficulty bracket (0.5★ steps) gets the same map that day. Clear it in osu!, come back to Hitlist, and it is marked as cleared; your streak and the last-7-days dots grow. Copy result turns the result into text you can paste. It is an ordinary ranked map, so it works in stable (needs the osu! API setup)
- You today: next to the Home greeting, your osu! rank and pp with the change since the last day you opened Hitlist (click to open your records)
- Open Hitlist from a bookmark: bookmark the Hitlist page, and when Hitlist is not running the page tells you to start it, then opens right there in the same tab once it is running (Settings → Bookmark Hitlist)

### Changed

- Reworked how Your mix, Today's picks, Daily Mix and New discoveries choose maps: maps very close to the ones you like now count much more, and maps that are close to everything (patterns with little character) are discounted. The daily rotation also favours the best matches. In a test on one player's osu! records that hides part of them and tries to predict them, hidden maps landing in the top 1% went from 13% to 20%, and in the top 10% from 47% to 65%
- Mixes build faster: Your mix took 4–9 seconds and now takes under 1 second, and the Daily Mix list went from 2 seconds to 0.1 (the first build after startup still takes a few seconds while the analysis results load). Other actions could stall for almost 2 seconds during a build; that is now under 1 second
- Prepared ahead: the mixes you opened before are built right after startup, and for the next day too, so they appear as soon as you open Home
- The song-mood grouping is now rebuilt in the background without blocking anything else (each rebuild used to stall for 3–5 seconds)
- The list of analysed maps is now loaded in small pieces, removing a freeze of about a second at startup
- Lists built from your records, such as pp gains and So close, are now remembered and appear instantly from the second time on (the first build could take about 10 seconds)
- Tidied Home: the tosu notice and the filters each take one line, card titles stay on one line, and the spacing between shelves is even. Content that arrives late no longer pushes the shelves below it
- The seek bar and volume slider are easier to grab, and hovering the seek bar shows the time at that position
- The title and play button now stay at the top while you scroll a list. After selecting a row, ↑ ↓ move the selection, Shift extends it and Enter starts the preview
- Japanese text now wraps at phrase boundaries
- Enlarged text that was too small and made text-only links easier to click

### Fixed

- Fixed different artists with the same romanised name being merged into one page (for example 夏央 and nao, or 凛 and Rin). Similar artists, search suggestions and new releases from followed artists now tell them apart the same way
- Fixed the left edge of Recommended mixes on Home being out of line with the other shelves

## [1.0.0] - 2026-12-08

### Added

- Full replay playback: watch a diagnosed replay from start to finish with the song from your osu! folder. Change the speed (0.25–2×), step frame by frame, seek, loop a section (around a miss, or Shift-drag on the timeline) and turn HD off. The cursor changes colour with the key held, and 100s, 50s, misses and slider breaks (estimated) appear where they happened. On the right: live combo, accuracy, pp so far, UR and offset, plus the osu! result (with pp if FC) and a list of misses (click to jump there). Below: a timeline with the difficulty graph (aim and speed) and miss marks, and a hit error bar at the bottom of the playfield. You can overlay the cursor of an earlier play of the same map to compare. Drop an .osr on the page or use "Open replay" to watch other players' replays too (needs the osu! API set up). Maps whose song isn't on your PC play without sound
- Leaderboards on the map page: below the difficulty list, a table shows rank, grade, score, accuracy, combo, misses, mods and pp for the selected difficulty. Switch between Global (top 10, up to 50) and Friends (rank among friends plus global rank), and your best score with its rank is always visible. Each difficulty row shows the grade you got (SS, S, A…). Scores are stable-only, like in the game (Ranked, Loved and Qualified maps; needs the osu! API set up)
- Open in Hitlist from the osu! site: a button for your bookmarks bar. Press it on a beatmap page on the osu! site and the same map opens in Hitlist (Settings → Open from the osu! site)
- Playback order like Apple Music: "Play Next" in the right-click menu puts a song right after the current one, and "Play Last" puts it after the songs you added. The queue shows "Playing Next" and "Continue Playing" separately. Repeat cycles through off, all and one
- Beat mix: when a preview moves to the next song, the two are overlapped with their beats and bar starts lined up, and the tempo is nudged closer (toggle "Beat mix" in the queue)
- Smart playlists: save Search filters with a name and they appear in the sidebar, running again every time you open them so new maps join on their own
- Pinning: pin playlists, smart playlists, mixes, mappers and artists in the sidebar to keep them right under Favorites
- The Multi tab is now a console for osu! multiplayer rooms: make a room or join one by ID, change maps and mods, start (with a chosen delay) and abort, see who is ready, pass host, invite and kick, chat, and see results. Line maps up in Up next to send the next one after each game, and optionally start once everyone is ready. Any map can be sent with "Send to the multi room" or "Add to Multi's up next" in its right-click menu (osu! stable; needs your osu! IRC password)
- Replay diagnosis: reads the replays osu! (stable) saved and describes your timing and aim habits in words and charts. Overall early or late (with an offset hint), streams versus jumps, falling behind late in long streams, left versus right key, where your hits sit on the circle, undershooting or overshooting jumps, misses by direction of movement, and a miss breakdown. Also breaks results down by note gap, song section and turn angle, and shows how they move from play to play. Missed patterns are listed as small diagrams; click one to replay that moment with your cursor movement. The replay screen has a timeline that lines up each note's correct timing with when you actually pressed, and HD replays can be viewed with HD off. Judgement follows stable's notelock, and misses caused by notelock are counted separately. Aim gets a hit-position plot for each direction, distance and turn angle. Press F2 on the osu! results screen to save a replay and its diagnosis opens automatically (Plays → Replay diagnosis)
- Build a playlist automatically: set stars, mod, type, style, BPM, length, genre, language, ranked year, keywords and more, and Hitlist picks matching maps. Remove the ones you don't want, use "Pick again" for a different set, then save it as a playlist (Library → Auto-build)
- Import from a music app: paste the URL of a public Spotify, YouTube or Apple Music playlist (or album), or a list of song names, and Hitlist finds a map for each song and makes a playlist (Library → From a music app; no login needed)
- Pick from osu! with a key: press a key in osu! (stable) song select and Hitlist picks a map and moves osu! to it. Keep pressing to hop from map to map (works with or without osu!direct). Each source gets its own key (combinations with Ctrl, Alt and Shift work too; sources that share a key are pooled). Sources are Auto (within your level, favouring liked maps and avoiding ones you just played), Liked, your playlists, and four that start from the map currently selected in osu!: similar patterns, similar sound, same artist and same mapper. All of them pick from maps already in osu!. A key can also be given to search-box commands: type something like "Mita !r" or "Kumocha !p" into osu!'s search box and press the key, and Hitlist searches with those conditions (a mapper or words, status, stars, BPM and AR, plus the Search page's map type, style, pp, song genre, language and so on, and conditions osu! search does not have: !sim (patterns like the current map), !like (favours maps close to your liked ones), !weak (patterns you struggle with), !nearfc (nearly full-comboed) and !unplayed. The common ones have one or two letter forms (!s !h !x !f !u !j !st !t; @ for maps you have, + for maps you don't; numbers such as 6+ or 5-6 need no !), and repeating the same conditions is faster because the next candidates are prepared ahead) and picks a match; press it again with an empty search box to keep picking with the same conditions. Maps that are not in osu! are downloaded and handed over. Keys can also rate the map selected in osu! (like the map, like the song, not for me) or add it to a playlist, on the results screen too; maps marked "not for me" are never picked again and osu! moves on to the next one (Settings → Pick from osu! with a key)
- You can also open the app by typing hitlist.localhost:5178 in the browser's address bar. After the first visit, typing "hitlist" is enough for it to show up in the suggestions

### Changed

- Easier-to-read leaderboard and grades: grade letters (SS, S, A, B, C, D) are larger and coloured like on osu!, and your own row has a line on its left
- Faster friend leaderboard: friends already in the world top 50 are reused, and only the rest are fetched, in parallel and separately from other requests. It starts loading in the background before you press "Friends", adds players as they arrive, and remembers fetched ranks for 10 minutes
- What's New now tracks read state per item: the dot on the left marks unread. Opening, previewing or pressing the dot marks it read, and pressing the dot again marks it unread. "Mark all as read" clears them at once (leaving the page used to mark everything read)
- List pages (mixes, playlists, artists, mappers) now have wide "Play" and "Shuffle" buttons side by side, and the large cover art has softer corners and shadow
- Security: updates are now installed only after their publisher signature is verified. Files with a matching name in Downloads or on the desktop are no longer used
- Security: stricter origin checks stop other websites and other local pages from driving Hitlist. Hitlist can no longer be embedded in other sites, and what the page may load is restricted
- Performance: pp results now redraw only the cards and rows that changed instead of the whole screen. Typing in search, likes and the playback position are lighter too
- Performance: analysed-map records are now appended instead of being rewritten in full each time (analysis could freeze the app for seconds)
- Rows in the Search list also got a "Later" button
- Mapper page: after showing the list from the last visit, it now refetches in the background so new Pending and WIP maps show up (an old list could be missing new maps)
- Copy a map's osu! website link straight from Share in the right-click menu. The map page's "…" menu and the share sheet also got a map link option
- Easier map changes in Multi: other difficulties of the current song sit under the current map and switch with one click. Search for a map and click a difficulty to put it in the room right away. Maps in Up next can have their difficulty changed too
- A Multi button on the map page: sends the selected difficulty straight to the room, or adds it to Up next when there is no room. "Open on the osu! website" in the right-click menu moved out of "Go to" to the top level
- Faster start: screens you don't need at first (settings, friends, multi, plays…) now load on demand, and fonts no longer block the first paint

### Fixed

- Search list difficulty column: the star text no longer shifts depending on how many difficulties a set has (stars on top, color marks below)

## [0.9.0] - 2026-12-02

### Added

- Home now has Qualified maps you might like (soon-to-be-ranked maps whose patterns are close to your taste)
- Watch maps: press the bell on a Pending, WIP, Graveyard or Qualified map's page to be told when its status changes or it's updated
- Use from your phone: use Hitlist on your PC from a phone browser on the same Wi-Fi. Home shelves (new, popular, ranked soon), search (filter by status, ★, BPM, length, AR, OD, CS, genre and language), pages for maps, mappers and artists, pick a difficulty to open in osu! on your PC, like, and add to playlists (Settings → Use from your phone).
- Phone previews: they play on through the list, and the song and cover show on the lock screen and in the iPhone Dynamic Island. Add it to your home screen to open it like an app, with an icon.
- Control osu! from your phone: send arrows, select, back, random, retry (sent as a hold), skip, volume and mods from a remote on your phone. It follows the current scene (song select, playing, results). Only when turned on in Settings, and only while osu! is the front window.
- Phone as a pp counter: turn your phone sideways to fill the screen with your current play (pp, accuracy, combo, misses, UR). The screen stays on while it's showing.
- Discord status: just turn it on to show the map you're playing (song, difficulty and cover, optionally mods, accuracy and pp) as your “Playing” status (Settings → tosu)
- Added a tosu section to Settings, so it's clear which features need tosu
- Home now tells newcomers what tosu adds (it goes away once tosu connects)
- Pie menu: hold the right button on a card or row and drag to pick an action from a ring around the cover (up: like song, left: like map, right: map preview, down: send to osu!; drag far down to add to a playlist; labels follow the map's state)
- Home now has Your week (plays, time, accuracy and FCs over the last 7 days, plus your most-played map)
- Qualified tags now show an estimate of when the map will be ranked (~N days)

### Changed

- Settings now shows one section at a time, picked from a list on the left, instead of one long scroll
- Security hardening: Hitlist now checks the destination and origin of requests so other sites can't drive it. The phone entrance accepts home-network devices only, blocks repeated wrong secrets, and is rate-limited.
- Reworked the shortcut list with keys on the left and descriptions on the right (mouse actions are split into where and what)
- Popular maps now come from maps ranked in the last 45 days, so the shelf keeps changing
- Shelves now show arrows when you hover their left or right edge (middle-drag panning was removed as hard to discover)

### Fixed

- Hover previews and scrolling on a card's ★ line sometimes did nothing
- The send-to-osu! button in Search rows was larger than the other row buttons
- The New shelf sometimes took a while to appear after opening (it now shows the last result first and no longer waits behind slow requests)

## [0.8.0] - 2026-12-01

### Added

- Practice sessions: pick 30 or 60 minutes and get warm-up → edge maps → cool-down as one list (Plays → Today's practice)
- So close: maps where 1–3 misses cost you the FC, and no-miss plays that fell short of an S
- pp gains: your top 100 ordered by how much pp a replay would likely add now
- Mapper fit: mappers you score better or worse on than usual, plus unplayed maps by the ones you play well
- Fatigue watch: a reminder to take a break when your accuracy or timing drops during a long session, or when repeating one map makes you worse
- Home now has Today's spotlight (the map closest to your taste), Today's practice cards and Mappers you like most
- Home now has shortcut chips, a list-style shelf with Play all, and mix cards that show their first three songs
- Drag and drop maps: drop cards or rows onto Liked, Picks or a playlist, the player bar (queue) or the download button (send to osu!). Selected rows move together. Dropped outside the app, they become osu! links.
- Rest the cursor on a cover to hear a preview; move away to stop (can be turned off in Settings)
- Switch difficulty right on a card: scroll or drag up/down on the ★ line (Alt+scroll anywhere on the card). Double-click to reset.
- Multi-select list rows (Ctrl, Shift) to add to Picks, send to osu! or queue in bulk. Double-click a row to preview.
- Adjust volume and seek with the scroll wheel. Middle-drag to grab and move shelves and the page.
- For newcomers: an intro line on the welcome screen and a short how-it-works strip on Home (preview, rate, send to osu!)
- Menu items and page headers now say what each page is for
- A startup screen, and clearer guidance when the app can't connect (it retries on its own and has a Try again button)
- Shortcuts: M to mute or unmute, Ctrl+↑/↓ for volume
- Settings now has a section index at the top

### Changed

- The map page now shows BPM, AR, OD and CS in the difficulty list and the header
- Reordered the Home shelves so map shelves and mix shelves alternate, with fewer For You tiles and a Today's practice band
- Home quick tiles now fill 4 or 2 columns evenly, and the collection status moved to the bottom of the page
- Regrouped For You on the Mixes page by purpose (from your taste, to improve, from your recent plays)
- Work-in-progress (WIP) maps are no longer included in mixes and sessions
- The rating queue now shows three maps at first (Show all expands it)
- Clicking the current page in the menu again now scrolls back to the top
- Long titles now wrap evenly instead of leaving a stray character on the last line
- Moved the post-play rating card to the bottom right, and tidied disabled buttons, the empty Friends screen and received-list artwork

### Fixed

- New maps from some followed mappers were missing from “New from mappers you follow” and notifications when you follow 9 or more (now up to 40)
- Playback took a while to start right after opening the app
- The pick image dialog was squeezed into a narrow, broken layout
- Some tags (Odd rhythm, Stacks and others) had a colored box behind them in the Type column
- Rows in the rating queue were not left-aligned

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

[1.2.0]: https://github.com/samonmcsr/hitlist/releases/tag/v1.2.0
[1.0.0]: https://github.com/samonmcsr/hitlist/releases/tag/v1.0.0
[0.9.0]: https://github.com/samonmcsr/hitlist/releases/tag/v0.9.0
[0.8.0]: https://github.com/samonmcsr/hitlist/releases/tag/v0.8.0
[0.7.0]: https://github.com/samonmcsr/hitlist/releases/tag/v0.7.0
[0.6.1]: https://github.com/samonmcsr/hitlist/releases/tag/v0.6.1
[0.6.0]: https://github.com/samonmcsr/hitlist/releases/tag/v0.6.0
[0.5.3]: https://github.com/samonmcsr/hitlist/releases/tag/v0.5.3
[0.5.2]: https://github.com/samonmcsr/hitlist/releases/tag/v0.5.2
