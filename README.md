# MyNotch

**A tiny notch for your Windows screen. Music, productivity, AI and widgets, one hover away.**

[Download V26.4](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/download/V26.4/MyNotch-Setup.exe) · [Project website](https://rjvksharma762-glitch.github.io/Rajat-MyNotch/) · [Release notes](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/tag/V26.4) · [Privacy policy](https://rjvksharma762-glitch.github.io/Rajat-MyNotch/privacy.html) · [Security policy](SECURITY.md)

![MyNotch Home with music controls and quick tools](screenshots/v26.3/home.png)

MyNotch is a lightweight Windows companion built with C#, WPF and .NET 8. It stays compact above your workspace, then expands into a full interactive island when you need it.

## Recommended release V26.4

![Mini-player toolbar with Back, Music, YouTube, Compact, Hide and Close](screenshots/v26.3/mini-player.png)

MyNotch V26.4 for Windows 11 x64 · Build 1.0.26.4

### What's new in V26.4

- **Keyboard shortcuts.** In Settings → Behavior → Keyboard shortcuts, change or disable Search, Ask AI and AWS Quick individually. If another app owns the new shortcut, MyNotch tries to restore your previous one.
- **Multiple displays.** Select a monitor by its Windows device name. If it disconnects, the notch moves to the primary display. The mini player rechecks its position when the display layout changes.
- **Music and artwork.** The player refreshes when the page title or audio changes, retries missing track details and uses the album artist when the artist is missing. Browser and title checks improve source detection. Spotify Web gets a green play badge.
- **Animation and memory use.** The cover and waveform share a timer. Paused playback and reduced motion use fewer updates, and decoded artwork is limited to 768 pixels on its longest side. Reversing an animation skips the usual delay.
- **Local diagnostics.** Open Settings → About → Diagnostics for a summary. Detailed crash logs rotate at 1 MiB. MyNotch does not send crash reports automatically.
- **Setup and updates.** Fixed a setup error that could stop installation before it started. Setup now records version information and logs. The updater retries temporary HTTP failures once and verifies the installer size and SHA-256 before offering installation.

Some browsers hide track titles and may show a browser badge. When restoring paused playback, artwork may appear after Windows sends the cover.

### Mini Player 2.0

- **Switch views without losing your place.** Choose Compact for a smaller player. Select Full player or press Esc to return to the same page and song.
- **Seek in either view.** Click or drag the MyNotch timeline, even when YouTube Music disables its own seek bar in a narrow window. The time label stays in place while you drag. Live streams without a fixed duration hide the slider.
- **Keep listening in compact mode.** Fixed Play opening the full window and Next leaving the new song stalled at the start. Play and Pause now use drawn icons so missing fonts can’t turn them into boxes.
- **Follow the current track.** The notch and mini player show the YouTube Music badge instead of Edge. Track changes refresh the title, artist, artwork and progress. Late cover art from a previous song is discarded.
- **Find your next track.** Open More for favorites and Up next when the site provides queue details. The player remembers its window size and position.

### Everyday improvements

- Album artwork fades in and album-based accent colors transition smoothly. Reduce Motion is respected. Paused players stop updating the waveform.
- Hover detection follows the visible island, and quick reversals during expansion are smoother.
- Notifications arriving together share one summary. Individual messages stay in Alerts.
- MyNotch keeps a previous settings copy for recovery and limits automatic restarts after a fatal error to one attempt in ten minutes.
- Daily GitHub release checks are on by default. Automatic downloads are optional. MyNotch checks installer size and SHA-256 before offering setup, and installation requires approval. Manage these options in Settings under Updates.

### More features

- **YouTube Music** shows its icon beside the album art in Whole Bar mode. Long titles scroll when motion is enabled. When the next cover is late, the bar temporarily shows a placeholder.
- **Audio output** shows the current speaker or headphone name in Media. The vertical volume slider now increases upward.
- **Customization** lets you right-click the bar to change the layout, tabs or appearance. Settings search shows a match count and supports Enter and Shift+Enter.
- **Themes and layout** improve readability on glass backgrounds and give media controls more room in narrow windows.

- **Four Now Playing styles:** Classic, Player pill, Pill on bar hover and Whole bar. The pill takes its accent from the album art and reacts to the PC's audio level without recording it.
- **Optional auto-hide:** the notch can slide out of view while another app is in front; hold the middle mouse button at the screen's top edge to show it again. Line mode remains available as an alternative.
- **Customizable Home:** arrange screenshot, snip, recording, apps and file shortcuts in Quick tools.
- **Widgets and desktop buddies:** resize island widgets, pin them on the bar or place them on the desktop.
- **AI and app launcher improvements:** add installed apps or OpenAI-compatible services directly from the notch, with optional read-only Google integration.

## Watch MyNotch V26.3

[![Watch the 42-second MyNotch tour featuring Mini Player 2.0](demo/poster-v26.3.png)](https://rjvksharma762-glitch.github.io/Rajat-MyNotch/#demo)

[Watch the silent tour](https://rjvksharma762-glitch.github.io/Rajat-MyNotch/#demo) · [Download the MP4](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/download/V26.3/MyNotch-V26.3.mp4)

Watch Mini Player 2.0 seek and switch tracks, then explore alert history, widgets, AI, app shortcuts, themes and GitHub update settings.

## Screenshots

[Download all 13 PNGs, including the toolbar (ZIP)](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/download/V26.3/MyNotch-V26.3-screenshots.zip)

These views are rendered from MyNotch V26.3 with sample tracks, widget data and chat messages. Themes, content and layouts are customizable.

| Media player | Widgets |
|:--:|:--:|
| ![Media player with vinyl and playback controls](screenshots/v26.3/media.png) | ![Clock, music, timer and system widgets](screenshots/v26.3/widgets.png) |
| **AI connections** | **App launcher** |
| ![Ask AI and AI connections](screenshots/v26.3/ai.png) | ![App launcher with Add app tile](screenshots/v26.3/addapp.png) |

**New in V26.3**

| Compact player and seek bar | Updated artwork after skipping |
|:--:|:--:|
| ![Mini Player 2.0 with the Full player button, timeline and More menu](screenshots/v26.3/compact.png) | ![New song title and album cover](screenshots/v26.3/next.png) |
| **Individual alert history** | **Update preferences** |
| ![Alerts from Calendar and Mail](screenshots/v26.3/alerts.png) | ![Daily checks, automatic download option and Check now button](screenshots/v26.3/updates.png) |

**Appearance and behavior**

| Black theme | Glass theme |
|:--:|:--:|
| ![Theme and behavior settings](screenshots/v26.3/settings.png) | ![Glass theme settings](screenshots/v26.3/glass.png) |

**Compact Whole Bar mode**

![Compact bar with media artwork and track details](screenshots/v26.3/bar.png)

## Features

### The bar and island
- Customize the left, center and right of the slim bar with a status buddy, album art, clock, date, battery, privacy dots, timer, weather, CPU, Wi-Fi and more.
- Open on hover, click or a hover delay; a quick pass-through is ignored. Opening the island leaves keyboard focus in your current app unless you use a text field.
- Line mode for busy workspaces, optional complete notch auto-hide, multi-monitor placement and full-screen hiding.
- Navigate Home, Media, Alerts, Calendar, Shelf, Widgets, AI, Apps, Timer and System with mouse, swipe or keyboard shortcuts.

### Music and media
- Album art, spinning vinyl, previous-song and up-next tiles, seek bar, shuffle, repeat, volume and output switching.
- Synced lyrics via LRCLIB where available; lyrics are cached locally.
- Media controls work with Spotify, YouTube in the browser, Media Player and apps that expose Windows media controls. Shuffle and repeat depend on app support.
- Web mini player for YouTube Music and other supported web media.

### AI, search and apps
- Ask AI with Alt + A: ChatGPT, Claude, Gemini, Perplexity, Ollama or a compatible custom service. Presets include Mistral, Groq, DeepSeek, OpenRouter, Together and xAI Grok.
- AI API keys and Google OAuth credentials are stored in Windows Credential Manager. Google integration is optional and uses read-only Gmail and Calendar permissions.
- If sharing is enabled, relevant AI requests can include unread email senders, subjects and snippets, plus today’s calendar start times, titles and locations. Confirmation is enabled by default, but can be disabled in Settings → AI. Keep confirmation on and disable sharing for sensitive accounts.
- Use trusted HTTPS endpoints for remote AI providers. HTTP is unencrypted and should only be used for a trusted local service such as Ollama on localhost.
- Alt + Space searches apps, files, folders and Windows settings; it can also calculate and search the web.
- Add apps from the Start menu, program files, shortcuts or files; arrange your launcher with real app icons.

### Widgets, buddies and productivity
- Four widget sizes for flip clock, weather, battery/CPU/memory/volume, Ask AI, screen time, app launcher, network speed, calendar and more.
- Desktop widgets with drag-to-arrange and layout lock. Desktop buddies react to music, focus timers, nighttime and battery levels.
- Pomodoro, countdown and stopwatch; a timer progress line appears on the closed bar.
- Quick tools for screenshot, snipping, screen recording and editable app/file shortcuts.
- File shelf, clipboard history, window stash, camera/mic indicators, screen time and quick Wi-Fi, Bluetooth, dark mode and mute toggles.
- Recent Windows alerts grouped by app when notification access is available; supported meeting controls for Teams, Zoom and Google Meet.

### Look and feel
- Auto, Black, Light, Translucent, Glass, Soft glass, Mica and High contrast themes.
- Compact to extra-large sizes, animation speed and Reduce motion; searchable settings and live bar preview.
- Settings apply locally in your Windows user profile.

## Install MyNotch V26.4

1. [Download MyNotch-Setup.exe](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/download/V26.4/MyNotch-Setup.exe) from the [V26.4 release](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/tag/V26.4) (67.7 MB).
2. Verify the SHA-256 checksum below, then run the installer if you trust the download. It is a per-user installer and does not need administrator rights.
3. Launch MyNotch from your Start menu. Choose Start with Windows in its tray menu if you want it to launch automatically.
4. Move your pointer to the top of your screen to open the notch.

### Verify the download

```powershell
Get-FileHash .\MyNotch-Setup.exe -Algorithm SHA256
```

Expected SHA-256 for V26.4:

`1c19d5d4b05badd8a58557e3a36f883db32e88169a22053d5505337cab1029f1`

The installer is not code-signed yet. Windows SmartScreen may show a warning. A matching checksum verifies that your downloaded file matches the release asset; it is not a guarantee of safety.

## Keyboard shortcuts

| Default shortcut | Action |
| --- | --- |
| Alt + Space | Search apps, files and settings |
| Alt + A | Ask AI |
| Ctrl + Alt + Q | Open AWS Quick, if installed |
| Esc | Close the island |
| Arrow keys / numbers | Change pages when open |

## Important notes

- Developed and tested on Windows 11. Windows 10 is not fully tested.
- This is an early build: some features depend on Windows or third-party app support. Notification reading needs the MSIX build and notification access. Live market prices are not connected.
- Settings and credentials are stored locally; online features (including GitHub update checks, weather, lyrics, web icons, web media, AI and optional Google sign-in) contact their respective services. See the [V26.4 privacy policy](https://rjvksharma762-glitch.github.io/Rajat-MyNotch/privacy.html) for details.
- To uninstall: Windows Settings > Apps > Installed apps > MyNotch > Uninstall. Settings remain in `%LocalAppData%\MyNotch` unless you remove them yourself.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/issues). For a suspected security vulnerability, use [private vulnerability reporting](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/security/advisories/new) instead. Do not post credentials or personal data. See the [security policy](SECURITY.md).
