# Changelog

What changed for you in each release, newest first. The full notes, install and upgrade steps are on each release page.

## [0.9.19](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.19) · 2026-12-04

- Scrape language: 18 languages for metadata (needs the TMDB plugin 2.7.0); collection names use the server's metadata language
- Web player: when converting a file for the browser fails midway, playback stops with a clear message, the episode is not marked as watched and progress stays where it broke
- Cloud drives: when the source ends a range early, the server closes the connection so players retry instead of treating a short reply as complete
- Cloud drives: a slow direct link is waited for up to 25 seconds before falling back, and several viewers of the same file share one link request
- Apple devices: HLS now declares the peak segment bitrate (with the average alongside), so high-bitrate Dolby Vision files are no longer refused midway
- Runtime is taken from the video and audio tracks, so a long subtitle track no longer stretches it; re-read an item's media info to update one already in the library
- Member avatars: members can crop their own avatar in the web player, administrators can adjust or clear the crop, and Emby and Jellyfin apps get the cropped picture
- Subtitle search shows more details for each candidate and which one the plugin recommends
- Audio track names no longer repeat the codec
- The "Watching from outside" card lists this server's addresses
- Security: server identity, licences and the official plugin catalog use dual Ed25519 + ML-DSA-65 signatures. The server fingerprint on the System page changes once after this update. Server plans in Kryspal Player need the matching app update
- Downgrading to 0.9.18 after this update keeps your licence active

## [0.9.18](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.18) · 2026-11-23

- Network access plugin with Tailscale built in (free on every plan): an https address on ts.net, with the certificate requested automatically
- Sign in and check the state in the plugin's own settings; System → Network now only shows the address
- Passwordless sign-in by Tailscale account: an administrator binds people, or members bind themselves in their own settings, confirming with their password or PIN. Administrator accounts always need a password
- When someone is no longer seen on the network, passwordless sign-in pauses by itself
- A "Watching from outside" card with steps and a QR code
- Uninstalling the plugin signs this device out of the network
- Kryspal apps can now sign in through a reverse proxy such as Nginx, and the admin console tells you when the proxy did not pass the address on
- Cloud drives: when playback reconnects midway, a still-valid cached direct link is used first, so the drive is asked for fewer links
- After a scan task ends it shows how many items were added, updated and went missing; finished tasks no longer show a progress bar
- Fixed: the first screen of ASS subtitles now shows while paused in the web player
- Fixed: in the web player's fill-the-screen mode, or after the window is resized while playing, ASS lines at the bottom stay inside the picture
- Danmaku on the same row keep a gap between them instead of overlapping
- Plugin SDK v0.12.0: the network access and network identity capabilities, the Plugin.Uninstall callback before an uninstall, and CheckIdentities. Needs server 0.9.18
- Security: Go 1.27.4 (fixes an HTTP flaw that could crash the server) and PostgreSQL 16.16, plus minor updates of third-party libraries

## [0.9.17](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.17) · 2026-11-16

- A calmer layout: the sections now sit in a row of tabs below the featured image, and a round search button at the left end of the row searches the source you are in
- Posters can carry badges and a status or progress ring. On a computer, rest the pointer on a poster to see a larger card with a wide image, synopsis, ratings and the main action; on a phone, press and hold
- Request several titles at once: select up to 50, rank your preferences once (for example by version) and check each row on a confirmation sheet before sending
- My requests is now three lists (in progress, in library, declined) with a thin progress bar on each row, and every source has its own entry
- My subscriptions: what you follow through a plugin, with actions such as unsubscribe and a form to create a new subscription, including searching for people or studios as you type
- Calendar: posters ordered by date, one week at a time, for releases and new episodes of what you follow or requested. Subscriptions and the calendar appear only for plugins that offer them
- Plugin SDK v0.11.0: page actions, member subscriptions with a new-subscription form, a calendar, batch work actions, preference tags on choices, posters cut from wide images, more concurrent image downloads and a library-files summary for plugins the administrator allows. Needs server 0.9.17
- Fixed: Kryspal apps no longer fall back to a stream from the server when the chosen audio track is not the first one in the file
- Catalog and admin lists can be filtered by lossless audio, and playlists report their total running time (used by the apps)
- Images: more widths up to 3840 and never enlarged; the web player's background picks a 2560 or 3840 wide image on 1440p and 4K screens

## [0.9.16](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.16) · 2026-11-06

- Discover: a new page in the web player, shown only when a plugin provides it and an administrator allows it for the member. Plugins define the pages: tabs, rows of posters, landscape images or entry cards, a large banner, filters and sort, title details with cast, studios and trailers, and search grouped by source
- Discover knows your library: a title you already have opens its detail page, with a choice when several libraries hold it; a Not in library switch hides what you have
- Requests go through the plugin as the member, with a status on each title, a choice of seasons for series, and a My requests list that shows the download stage and the expected time when the plugin knows them
- Recommendations: a plugin may suggest titles based on your library and watch history; off until an administrator allows it for that plugin, and each member can stop sharing their watch history in settings
- Plugin logos in Discover follow the light or dark theme
- Seerr connector 1.0.0 in the official plugin catalog, not installed with the server
- Rule collections (PRO): build a collection from rules (genre, year, resolution, rating, tags and more), with its own poster and background; collections show in search in their own group and on library pages
- External tags survive rescrapes, so rule collections and external tools can rely on them
- Versions: rename a version and pin the primary one from an item's files tab
- External tools: API keys can be limited to read-only library lookups or library sync; lookups by provider ID or product code, scans by path, and webhooks for version.added and version.removed
- Emby and Jellyfin compatibility: member avatars for tools such as Seerr; member IDs in Emby mode are 32 hexadecimal characters, as in Jellyfin mode, and existing logins keep working
- An "open in Emby" link from another tool opens the title in the web player
- Playback: asking how to play the next episode no longer interrupts the episode that is playing
- The web player top bar folds links it cannot fit into a More menu
- Esc goes back on every page of the web player
- Large libraries: renaming many files at once no longer trips the mass-missing guard, and marking many items missing stays fast
- A value from a file that is too long no longer makes a whole folder fail to save
- Media info shows "< 1 MB" for files under one megabyte

## [0.9.15](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.15) · 2026-11-03

- Playlists: create, reorder, play and shuffle your own lists of movies, episodes and whole series in the web player; each member's lists are private; up to 500 lists with 5000 entries each; included in every plan
- Emby and Jellyfin compatibility modes serve playlists to third-party players; Infuse can browse, build, sort and delete them
- Emby and Jellyfin imports can bring playlists along
- The Favorites page drops the in-progress tab; Continue watching on the home page already covers it
- Library sort by bitrate in Emby mode
- Images follow their EXIF orientation; uploaded images and avatars are stored upright
- A new library is watched right away, even while its folder is empty, and a remounted library root is watched again
- Removing an uploaded image rescans the item, so a local poster.jpg returns within seconds
- Members see the file path and strm target of a version, like admins
- Starting playback on a remote source reads much less data to prepare subtitles, and third-party players no longer trigger that read
- Install: --bind publishes the ports on one address; upgrades drop the old 7359/udp line and recreate a server that lost its network

## [0.9.14](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.14) · 2026-10-31

- Continue watching shows only the latest episode you watched of each series (in our web player and apps; other players are unchanged)
- Web player: the volume shows on screen when you change it with the arrow keys, and Media info shows the hls.js version
- PostgreSQL 18 is supported, including the official image

## [0.9.13](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.13) · 2026-10-29

- Search takes several words in any order, and a phrase in quotes; your last 20 searches are kept so you can run one again or delete it
- "Still watching?": after several episodes in a row with no action from you, the player pauses and asks; choose off, 2, 3 or 5 episodes
- Frame stepping: press . or , to go one frame forward or back
- Remove a series from Next up; watching a new episode of it brings it back
- Subtitles start a little larger, the same as in the apps
- Image subtitles (PGS) now move out of the way only for the part the control bar covers
- The Kryspal apps switch to your local network by themselves at home: the first time an administrator opens the admin console at home, the LAN discovery address is filled in for you
- Updating a member's profile without sending the permission settings no longer clears the existing ones, such as the administrator role
- Clearing the "app check failed" notice no longer crashes the server
- A disc image (ISO) on cloud storage no longer loses its disc info after a rescan; the ones already affected are read again before playback
- Continuous scraping now handles titles marked as needing a new scrape, and the "gave up" notice goes away by itself once they recover
- Paging through search results is faster

## [0.9.12-beta](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.12-beta) · 2026-10-28

- Trakt is now built in: it syncs watch history and adds Trakt community ratings to movies and series. There is nothing to install from the plugin center; each member's own Trakt connection works as before
- Continue watching also lists titles you finished and then started again, like Emby; a card with progress shows only the progress bar and the time left
- Previous and Next episode buttons, with Shift+P and Shift+N: at the end of a season playback goes on to the next season that has episodes, and skips specials
- Hide spoilers, off by default: episodes you have not watched get a blurred still and a folded synopsis
- An episode page shows the episode's own still beside the title
- Theme and light or dark apply only to the device you set them on
- A plugin can name each version of a title, and the name you write yourself ("title - version") still comes first
- When a plugin cannot be installed the plugin page says why
- A plugin loaded from the developer directory shows where it comes from instead of install and uninstall buttons
- Trakt and Bangumi plugins show their own icons
- Changing the address of a network storage account asks for the password again, so a saved password is never sent to a new address
- Reading media info for a whole library is part of STRM boost (PRO); reading a single title stays free, and the page shows an upgrade prompt when it is not included
- Bundled plugins updated: TMDB 2.6.0, OpenSubtitles 1.3.0 and Enhanced Metadata Recognition 1.3.0
- Web browsers no longer count toward the device limit
- A device that has not been used for 90 days releases its slot without being signed out, and takes a place in the queue again the next time it is used
- Servers whose clock runs slow no longer contact the license service every minute
- Changing your password in an app or the web player signs out every other device and keeps only the current one signed in; changing your PIN does the same
- Security hardening

## [0.9.11-beta](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.11-beta) · 2026-10-27

- Files that share a main name become one title with several versions, and a metadata plugin can name each version
- Find duplicates by catalog number as well as by title
- Plugins can show their own icon, and plugin settings are grouped with icons
- Rating badges show the source's logo and score, and you choose the source and a minimum score
- A community rating badge rule is built in, and the 1080P badge is retired
- Badge size and an outline are yours to pick, with a live preview
- Poster badge settings are shorter: a compact rule list, a side panel, and changes save by themselves
- The title page groups its facts by meaning, with up to three ratings and the genres on their own row
- On narrow screens the filters fold behind one icon
- Search puts closer matches first, including pinyin initials
- Shift+N and Shift+P jump to the next and previous episode, and Esc closes the next-episode card
- Search results keep going: titles load as you scroll, and Show more reveals more actors
- Danmaku sliders move in 5% steps and save a second after you stop
- The cast list in title management shows each person's photo
- About now lives at the bottom of the System status page
- Webhook messages carry the server's product name and version
- Signing out and similar requests no longer break the connection on macOS
- DB_HOST and DB_PORT for setups where containers cannot reach each other by name

## [0.9.10-beta](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.10-beta) · 2026-10-24

- Built-in webhooks, free on every plan: Emby-compatible messages for playback, watched, favorite and new-title events, with per-webhook events, members and libraries, optional signing, a test button and the last 50 deliveries.
- Automatic matching is decided by the metadata plugin instead of a fixed score; subtitles are downloaded automatically only when the subtitle plugin is sure they fit (needs TMDB 2.6.0, OpenSubtitles 1.3.0 and ASSRT 1.1.0).
- A video with incomplete media info, such as an older Blu-ray ISO, is read when you press play instead of failing.
- A title with several versions plays the main file by default in the web player, Emby apps and when casting; Emby apps get default audio and subtitle tracks from the member's preferences.
- Link a TV from the web player by typing the code the TV shows.
- Casting marks the title watched at the end and keeps the resume position.
- Server support for app offline downloads, except disc sources.
- System settings has eight tabs, and the attention cards have one fixed height.
- arm64 images are published again, next to amd64.

## [0.9.9-beta](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.9-beta) · 2026-10-23

- Network storage over WebDAV, free: add a NAS, rclone or OpenList address, pick folders, and the server scans and plays them without mounting anything. Sending the player straight to the storage is a PRO feature.
- Blu-ray ISOs and folders, embedded subtitles, intro and credits detection and split videos work on network sources as they do on local files.
- Each library can have its own value for a plugin setting, with a Scrape again button when the new value could change results; name recognition rules are tracked per library.
- Danmaku is off by default, shows its loading state, scrolls at the screen's refresh rate, and has a display area, font size and opacity settings.
- Posters and backdrops the scraper downloads are written next to the video in libraries with write-back on.

## [0.9.8-beta](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.8-beta) · 2026-10-22

- Blu-ray folders in movie libraries are added as one movie each and play like a Blu-ray ISO; a Blu-ray folder inside a show folder counts as one episode.
- Videos without a keyframe index (TS, M2TS, AVI and similar) start faster and no longer stall when you resume from the middle.
- A show whose episodes only match with absolute numbering is found again automatically.
- The Libraries cards on the home page are a row of their own that you can move or hide.
- New account sync, used with a sync plugin.
- The setup wizard returns the administrator to it if closed halfway, and the install script takes `--name` and `--port` so a second copy can run on the same machine.

## [0.9.7-beta](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.7-beta) · 2026-10-21

- The web player's search page suggests titles before you type, from your recent watches or the recently added.
- Videos without an index start faster in the web player and the apps, and playing from the start always begins at the very beginning.
- Float and other PCM audio can be converted and played; audio the server cannot decode is said plainly, with an external player offered.
- New setting Allowed web origins for opening the web page through a reverse proxy that rewrites the Host header.
- Memory use adjusts to the machine by itself, so small machines use less.

## [0.9.6-beta](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.6-beta) · 2026-10-20

- Dual-layer Dolby Vision (profile 7) videos play as Dolby Vision on devices that support only a single layer.
- A sleep timer, chapters on the progress bar, adjustable back and forward steps, and an undo after an automatic skip.
- Media keys, the lock screen and Chrome's media panel show the title and poster and can skip and change episode.
- A plugin can confirm a match, so a title it is certain about is matched without waiting for you.
- Poster badges can go in more corners, use your own icons and show a live preview; plugins can suggest badges for their tags.
- Subtitle auto-fill has a daily limit for each plugin.

## [0.9.5-beta](https://github.com/kryspal/kryspal-media/releases/tag/v0.9.5-beta) · 2026-10-19

First public beta.

- Web player with a home page, favorites, titles, people and search; original quality with no video transcoding; HLS, Dolby Vision signaling and AirPlay in Safari; casting to Chromecast and DLNA.
- Works with 3rd-party players for Emby and Jellyfin; move over from an existing Emby or Jellyfin server with libraries, members, metadata, images, watch history and favorites.
- Details and images from several sources, name recognition for difficult file names (PRO), real-time folder watching and actor pages with photo galleries.
- Subtitles: ASS styling, picture subtitles, adjustable delay and two tracks at once; Blu-ray ISO playback with PGS subtitles; skip buttons for intros and credits.
- Members with an optional PIN, parental controls (PRO), backup and restore (PRO), a task center, and three interface languages.
- Plugins you install, update and turn off in the console, an open-source Plugin SDK and six open-source plugins.
- FREE, PRO and MAX plans, and no online account needed.
