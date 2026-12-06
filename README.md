# MyNotch — a compact "notchflow" notch for Windows

## What's new in v22
- **Now playing style (Settings > Closed bar):** *Classic* is the card you know. *Player pill* turns Home's Now playing card into a pill: a round cover that spins while music plays, the title scrolling along the top, previous / pause / next as big buttons, and a soft sound-wave along the bottom that follows how loud your PC is playing (the same level the buddies use; nothing is recorded). The pill takes its colour from the album art. Click an empty part of it to open the Media page.
  - The pill sits in the same place as the old card, so Home does not change height and there is no gap.
  - **Classic is the default.** Nothing changes until you switch. Everything else (the closed bar, the buddies, the animations, the Media page) is exactly as in v21.
- **Hide the bar while an app is in front (v23, off by default):** Settings > Line mode > "Hide the bar completely while an app is in front". When an ordinary app window is in front, the bar slides up out of the screen. Put the mouse at the very top of the screen and hold the mouse wheel button (middle button) to pull it down; let go and move away and it slides up again after about 1.2 s. It never hides while the island is open, during a pop-up alert, a meeting, full-screen hiding, "opening an app", or Search. While it is on, line mode stands aside (your saved line-mode setting is not changed). It only moves the window, so animations, buddies and the song cover are untouched. Needs a mouse with a clickable wheel; a plain wheel roll is NOT supported (it would need a system-wide mouse hook).
  - New file: `MainWindow.AutoHide.cs`. One-line changes: `MainWindow.Line.cs` (line mode skips itself while this is on), `MainWindow.Features.cs` (`PlaceOnScreen` does not move a hidden bar), `MainWindow.xaml.cs` (starts the timer).
- **Whole bar (fourth choice of Now playing style):** while a song plays, the song covers the whole closed bar (cover, title, artist, moving bars). Hovering anywhere on the bar drops the player pill right under it. A new visual-only layer `SongCover` sits on top of the bar; nothing under it is moved, resized or hidden, so the bar's own items, line mode, the Home page, the small hover buttons and the 0.9 s "open the island" timer all behave as before. Choosing Classic, Player pill or Pill on bar hover gives the old looks.
  - New file: `MainWindow.SongCover.cs`. `MainWindow.xaml` gained the `SongCover` layer; `MainWindow.xaml.cs` gained 3 one-line calls (`UpdateSongCover`, `CoverHoverEnter`, `CoverHoverLeave`).
  - While the cover is up, the bar's other items (buddy, pinned widget, clock, date, battery) are only made invisible (Opacity) and come back afterwards. The song's own small hover buttons are left alone. Pop-up alerts and meeting info still win and the cover steps aside while they show.
  - Also fixed: the player under the bar now measures the bar's real screen position, so the gap seen in the first video should be gone.
- **Pill on bar hover (third choice of Now playing style):** while a song plays, resting the mouse on the song area of the closed bar (the cover and the little bars) drops the same player pill just under the bar, in its own small window. It folds away when the mouse leaves both the bar's song area and the pill, and it never stays up while the island is open. The bar's own small hover buttons and the "open the island after 0.9 s" timer are unchanged; the pill only adds. It does not take the keyboard from your app. Home also shows the pill in this mode.
  - New files: `PlayerDrop.cs` (the window) and `MainWindow.PillDrop.cs` (the hover wiring). In `MainWindow.xaml.cs` the two song-bar hover handlers each gained one call, and `Expand()` gained one line that closes the pill.
  - New file: `PlayerPill.cs`. Changed: `NotchSettings.cs` (one setting), `SettingsWindow.cs` (the switch), `MainWindow.xaml` (a name on the old card and a host for the pill), `MainWindow.Round2.cs` (shows and feeds the pill).

## What's new in v21 (part 2)
- **"Connect AI" and "Set up Google sign-in" windows restyled** (IslandDialogs.cs): same dark rounded look as Add an app / Add an AI, accent focus rings, pill buttons, and problems shown as a red note inside the window instead of a Windows pop-up. Google setup now shows its four steps as a numbered list. The "send this to the AI?" question and "Reset settings" keep the standard Windows Yes/No box on purpose.
- **"Add an AI" window redesigned** (AddAiWindow.cs): same dark rounded look as "Add an app", preset chips light up in the accent colour, fields have an accent focus ring, and Connect turns on when all four are filled. It does not close when you click away (so a pasted key isn't lost). The key still goes to Windows Credential Manager only.
- **"Add an app" window redesigned:** a dark rounded panel like the island, a search field with an accent ring, rows with icon squares (the real app icon replaces the letter once found), "Add" / "Added" on hover, ↑ ↓ Enter and Esc, pill buttons (Browse… and Add) and the thin dark scroll bar. It closes when you click away. (AddAppWindow.cs)
- **Home:** *Now playing* on the left and a **Quick tools** box on the right (2 tiles per row) with **Edit** and a round **+** button that adds a tile. *Up next* and *Focus* are no longer on Home (Calendar and Timer pages still have them).
- **Apps page · Edit:** the **Edit** link next to the hint text turns on edit mode: × removes an app button, ◀ ▶ moves it. **Done** finishes. Changes are saved and show up in the App launcher widget and in Settings → Pages & tabs.
- **Apps page · + Add app:** a dashed tile at the end of the grid opens **Add an app**: search the apps in your Start menu (with their real icons) and click one, or **Browse…** for any program, shortcut or file. The new button goes at the end ("Added …").
- **AI page scrolls:** the page is at most 470 px tall and scrolls inside; *AI connections* has its own scroll area (about 176 px) so every service is reachable.
- **AI page · + Add AI:** connect any OpenAI-compatible service. Presets: Mistral, Groq, DeepSeek, OpenRouter, Together, xAI Grok (address and model filled in; you paste the key). **Connect** works once Name, Address, Model and API key are filled. The key is stored in Windows Credential Manager (never in settings.json). Added AIs have a **Remove** button.
- **Ask with row:** click *● In Ask* / *○ Hidden* on a connected AI to show or hide its chip.

## What's new in v21 (part 1)
- **Home tiles:** the Home page now shows *Now playing* and your own tiles (see part 2 for the final layout: a *Quick tools* box). Defaults: **Screenshot**, **Screen recording**, **Snip region**, **Word** and **Any file** (asks which file to open). The Focus card and the "Connect Google" prompt are gone from Home (the timer page and the Apps page still have them).
  - **Edit** (top right of the tiles): × removes a tile, ◀ ▶ reorder, **+ Add tile** offers the capture tools, an installed app (Start-menu file picker) or a file. The same editor is in **Settings → Home** (▲ ▼, ✕, color, icon, name, target).
- **Capture tools (Windows' own Snipping Tool):** the island closes and hides itself first, so it's never in the picture.
  - **Screenshot** saves the whole monitor the island is on to *Pictures\Screenshots\Screenshot yyyy-MM-dd HH.mm.ss.png* and copies it to the clipboard ("Screenshot saved").
  - **Snip region** opens the Windows snipping overlay (`ms-screenclip:`); the snip goes to the clipboard.
  - **Screen recording** opens the Snipping Tool recorder (Windows 11); if that isn't available it opens the Snipping Tool and says "Press Record in the Snipping Tool".
- The music area on the left of the closed bar is unchanged. Existing settings are kept (new `HomeTiles` list + `SettingsVersion` = 21).

## What's new in v20
- **Desktop buddies:** small characters (Cat, Plant, Jellyfish, Fish, Robot, plus Blob, Equalizer and Campfire) that sit right on your wallpaper — no card, no background, just the buddy with a soft shadow. Only the buddy's shape is clickable; everything around it clicks through to the desktop.
  - **Add:** Settings → Widgets → *Desktop buddies* → click a buddy, or right-click any desktop widget/buddy → *Add buddy*.
  - **Move:** right-click → *Edit layout*, drag (16 px grid), × removes. **Right-click a buddy** to switch it, change its size (Small 40 · Medium 52 · Large 72 · XL 96 px) or remove it. The *Buddy size* slider sets all of them.
  - **Moods:** they move to the music that's playing (overall PC sound level), turn calm and blue while a focus timer runs, fall asleep with "z z" from 23:00 to 06:00, and turn amber and worried when the battery is at or below your low-battery level. Click one: it hops and says something. Every few seconds a random buddy hops; the cat and robot glance at your pointer when it's close. The plant grows a leaf per hour of active PC use (max 5, resets daily, only counts while MyNotch runs).
  - **Quiet buddies** turns off random hops and speech bubbles. *Reduced motion* keeps them still with eyes open; *Animation speed* stretches their hops.
  - They pause completely while a maximised or full-screen app covers that monitor.
- **Buddy corner** widget for the island's Widgets page (Small or Wide) shows your buddy with the same moods.

## Earlier: v19
- **Pass 2 · look:**
  - **Fluent line icons** replace emoji in MyNotch's own interface: bar buttons, tabs (with an icon next to each name; the selected tab's icon is in your accent colour), media and timer controls, System toggles, meeting buttons, search and the mini player. Windows 11 uses *Segoe Fluent Icons*; Windows 10 falls back to the matching *Segoe MDL2 Assets* icons. Emoji stay only in your own content (notification text, weather, your app buttons).
  - **Design tokens** in `App.xaml`: Surface0/1/2, RadiusS/M/L (12/16/20), SpaceS/M/L (8/16/24), text sizes (Caption 11, Small 12, Body 13, Title 15, Big 24). Every theme fills the surfaces, so cards, labels and numbers stay consistent.
  - **Readable glass:** on Translucent, Glass, Soft glass and Mica, cards get at least ~60% tint and a 1 px light edge, and muted text is brighter. If Windows *Transparency effects* is off or battery saver is on, glass themes switch to solid surfaces. The Alerts list and the Settings page always use solid cards.
  - **Real blur fix:** with *Real blur* on, the window now hugs the island exactly (it follows the island every frame), so there's no big blurred box around it any more. In blur mode the island has no drop shadow or glow. With *Real blur* off, Soft glass uses a stronger tint (≈ 72%) instead of acrylic, and Soft glass no longer turns blur back on once you've switched it off.
  - **Rolling digits:** the bar clock, timer and battery % roll only the digits that change (follows Reduce motion and Animation speed).

## Earlier: v18
- **Feels more physical:** the island opens with a small overshoot and closes with none; the shape moves first and the cards follow 90 ms later, one after another; the shadow trails behind.
- **Fewer accidental opens:** the pointer has to rest on the bar for 70 ms, a quick pass-through is ignored, and nothing opens while a mouse button is held. Notch settings → Behavior → *Open on* (Hover / Click / Hover + delay) and *Open delay*.
- **Doesn't take your keyboard:** opening or clicking the island leaves typing in your app. Only text boxes (AI) and clicks on an empty part of the open island take the keyboard; it goes back when the island closes.
- **Reduce motion** and **Animation speed** (Snappy / Normal / Calm / Slow): Behavior → Animation, or the island's Settings page.
- **Status buddy:** the green dot is now a small buddy. It breathes, dances to music, hops on a notification, turns red in a meeting or while the mic is on (amber while a timer runs), waves when you hover it, and opens the island when clicked.
- **Customizable bar:** Notch settings → Bar & size → *Bar items*: choose what's on the left, centre and right (Buddy, Song art, Pinned widget, Clock, Date, Search, Bell, Battery, Camera/mic dots, Timer, Weather, CPU, Wi-Fi). New default: Buddy + Song art · Clock · Battery. Search (Alt + Space) and alerts (Alerts tab) still work without their buttons. Right-click the bar → *Customize bar…*.
- **New music player (Media page):** the song that's playing sits in the middle with a **spinning vinyl** peeking out behind the cover. The **previous song** is tilted on the left and an **Up next** tile on the right; click either to skip. Under the title: **synced lyrics** (3 lines, the current one in the accent color), the seek bar, and **shuffle · previous · play/pause · next · repeat**. A **tall volume slider** sits on the right, and an accent **app tab** at the top right shows the app and time left.
  - Lyrics come from LRCLIB (free) and are cached in `%LocalAppData%\MyNotch\lyrics`. Some songs don't have any; the lyrics area then hides. Turn lyrics off in Settings → Appearance → Music player.
  - Windows doesn't share an app's queue, so **Up next** has no cover. The previous song is remembered by MyNotch.
  - Shuffle and repeat only work if the app playing supports them.
  - **YT Music** playing in Chrome, Edge, Firefox, Brave or Opera (or in the mini player) is shown as YT Music with its own icon.
- **Music buddies:** a little character (Blob, Cat, Jellyfish, Robot, Equalizer or Campfire) dances to what's playing, at the corner of the cover, next to the album art on the closed bar, in the Tall/Large music widget, and as its own **Music buddy** widget. It reacts to how loud your PC is playing (Windows' peak meter; nothing is recorded) and dozes off when you pause. Pick one in Settings → Appearance → Music player, or on the island's Settings page.
- **Widgets v2:** four sizes (Small 1×1, Wide 2×1, Tall 1×2, Large 2×2) and new widgets that each lead with one big number or picture: **Flip clock**, **Weather** with the next hours and 3 days (Large), **System rings** (battery, CPU, memory, volume), **Ask AI**, **Screen time**, **App launcher** (your app buttons with real icons), **Markets** (your symbols; live prices aren't connected yet), a bigger **Now playing** and a **Month** calendar. Right-click a widget on the Widgets page → *Size* to resize it, or use Notch settings → Widgets.
- **Strip view:** Notch settings → Widgets → Layout → *Strip* (or the island's Settings page) shows your widgets in one row you scroll sideways.
- **Desktop widgets:** Notch settings → Widgets → *Show widgets on the desktop*, the tray menu → *Desktop widgets*, or the island's Settings page. They sit on your wallpaper behind your windows (press Win + D to see them). Right-click a desktop widget to add, resize or remove widgets, or choose **Edit layout** to drag them on a 20 px grid (× removes one, *Done editing* finishes). **Lock layout** stops accidental moves. Positions are saved per monitor.
- **Screen time** is counted by MyNotch itself while it runs (idle time over 2 minutes isn't counted), saved in `%LocalAppData%\MyNotch\screentime.json`.
- **New settings window:** sections on the left (Appearance, Bar & size, Behavior, Pages & tabs, Widgets, AI & accounts, Notifications, About), a "Find a setting" search box (Ctrl + F), grouped cards with switches, sliders and button choices, and a live preview of the closed bar. Changes apply and save instantly.
- **Widgets settings:** turn widgets on or off, reorder them, make each Small or Wide, pin one to the closed bar, °C/°F, update speed, and two new widgets: **Network** speed and **Stocks** (symbols only for now).
- **Only one MyNotch runs at a time:** starting a second copy shows the running one instead. The installed app also removes any old "Start with Windows" entry from the source version, so it can't start twice.
- **Real app icons:** app buttons on the Apps page, the Google tiles (Gmail, Calendar, Drive), app/file/folder search results, and a small badge for the app that's playing music (Home, Media, and next to the album art on the closed bar) now show the real icon. Programs and shortcuts use their own icon, app links like `spotify:` use the registered app (or its Start menu / Store entry), and websites use the site's icon, downloaded once. Icons are fetched on your PC and saved in `%LocalAppData%\MyNotch\icons`; if one can't be found, the emoji and colored square stay. Delete that folder to refresh them.
- **Seek bar fix** for the mini player and Media page.
- **Direction A, balanced:** the open island now fits each page exactly (no empty space at the bottom) and springs to the new height when you switch tabs. Home: the song card fills the left; Up next and Focus split its height evenly. Media: 112 px art with the title on top and the seek bar + controls at the bottom (play button in the accent), plus a slim **Volume** row you can drag. Alerts: the newest one has an accent stripe. Calendar: both cards the same height, date on top and timer at the bottom of the left card, and your next event's time in the accent. Cards sit 8 px apart.
- **Soft glass theme** (Settings → Theme → Soft glass): see-through with blur, white accent, rounder corners (32 px island, 22 px cards) and a soft shadow under the text. It turns on Real blur automatically and always uses the white accent.
- **Redesign, round 2: every page now matches "MyNotch final design v2".** Tabs in the design's order: Home · Media · Alerts · Calendar · Shelf · Widgets · AI · Apps · Settings (Timer and System are under **More ▾**). The open island is up to 640 px wide and at least 500 px tall. Keys 1–9 and 0 jump to the tabs in that order.
  - **Home:** four cards: *Now playing* (art, song, progress), *Up next* (your next event or meeting, with **Join**), *Focus* (start a Pomodoro with one click) and *Ask AI*.
  - **Media:** big album art on the left; the app and sound output on top (click it to switch speakers/headphones), title, artist, seek bar, and ⤮ shuffle · ⏮ · ⏯ · ⏭ · ⧉ mini player.
  - **Alerts:** one card per notification: colored app square, **App · sender**, the message, and how long ago.
  - **Calendar:** today and a quick timer (Start / +1 min) on the left, your schedule on the right.
  - **Shelf:** dropped files as tiles with a colored file-type square, and your clipboard history below.
  - **Widgets:** a 4-column grid; Now playing, Next event and Gmail tiles are double width.
  - **AI:** every AI as a chip (dimmed until connected), green-tinted answer bubbles, a rounded ask bar, *AI can read* tags and dashed suggestion chips.
  - **Apps:** Google tiles (Gmail with a red unread dot, Calendar, Drive; right-click for quick actions) and your app buttons in one 4-column grid, then **Accounts** (AWS Quick, Google).
  - **Settings (new, inside the island; ⚙ on the open bar):** Theme, Size (Compact 320×30 … Extra large 560×54), Island style, Pinned widget, and switches for line mode, full screen and asking before sending data to AI. **All settings…** opens the full settings window.
  - Settings reset once more on first start of this version (open size, tab row); your theme, colors and app buttons are kept.
- **Redesign, round 1 (look + animation):** the island now matches the MyNotch design: a solid near-black floating pill (#0B0B0C) with a 10 px gap from the top and a soft shadow, #18181B cards with 16 px corners, green accent (#3DDC97), Segoe UI Variable text with a monospaced clock and timer. Menus and tooltips are dark too. Opening: the island springs open first and the content fades in just after. Pages slide sideways with the same spring. A notification nudges the bar once; in line mode the line turns coral for 2 seconds. Respects Windows "Animation effects" off. **The first start applies the design's defaults once** (theme, accent, opacity, font, sizes); change anything afterwards in Notch settings. Prefer the old hanging-from-the-top shape? Notch settings → Look → Island style → Attached.
- **MSIX installer:** double-click **Build MSIX.bat**. It builds MyNotch, packs it as `Packaging\out\MyNotch_1.0.N.0.msix`, signs it with a certificate made for your PC, and installs it. After that MyNotch is in the Start menu like any app, **notifications work** (Windows asks once for notification access) and **Start with Windows** uses Settings → Apps → Startup. Needs the **.NET 8 SDK** and the **Windows SDK** (for makeappx and signtool). Run it again after changes; the version goes up automatically. Uninstall from Settings → Apps.
- **Fewer tabs + More:** only your favourite pages get a tab (default: Home · Music · AI · Alerts · Calendar). Everything else is under **More ▾**. Pick favourites in More → *Choose tabs…*, or right-click a tab → *Move to More*. A page you open from More gets a temporary tab while you're on it.
- **Text tabs:** the page dots are now named tabs (Home · Music · Timer · Apps · Clip · System · AI · Alerts · Calendar · Widgets). The current page is highlighted in your accent color. If they don't all fit, scroll the mouse wheel over the tab row to slide them sideways. Prefer the old dots? Notch settings → Pages → *Page switcher at the bottom* → Dots.
- **Pinned widget:** show one live value on the left of the closed bar, next to the status dot: Timer, CPU, Memory, Battery, Gmail unread, Next event ("in 12m"), Weather or Date. **Right-click the left side of the bar** to choose, or right-click a tile on the Widgets page → *Pin to the bar*, or Notch settings → Clock & weather. Click the pinned value to open its page. *Auto* keeps the old behaviour (song while music plays). Choose whether a playing song may replace your pin.
- **Alerts page** (page 8, or click 🔔): your recent notifications grouped by app, newest first, with how long ago each arrived. Right-click a notification to copy it, **Ask AI** to help reply, or dismiss it. **Clear all** empties the list. (Needs notification access; see Notes.)
- **Calendar page** (page 9): today's date, your Google Calendar events for today (click one to join its meeting link or open Calendar), a this-week strip, and a Timer shortcut.
- **Widgets page** (page 10, key 0): small tiles for Weather, CPU, Memory, Battery, Gmail, Next event, Timer, Now playing, Clipboard and Date. Click a tile to jump to its page. **Right-click** a tile to remove it or add another.
- **AI page** (page 7, or **Alt + A** from anywhere): ask **ChatGPT, Claude, Gemini, Perplexity, a local model (Ollama) or any OpenAI-compatible service** right in the notch. Connect each one on the page with its **API key** (from the provider's developer site; billed by them, separate from a ChatGPT Plus / Claude Pro subscription). **AWS Quick** and **Copilot** don't offer a chat API to other apps, so choosing them opens the app with your question copied. Keys are stored in **Windows Credential Manager**, never in settings.json. Search results now include an **Ask AI** item.
- **Google account** (Apps page): sign in once to see **unread Gmail** and **today's events**, get a pop-up for new email, and jump to Compose, New event or Drive. The AI can read your unread email subjects and today's calendar when your question is about them; it asks first (switch off in Notch settings → AI), and each source can be turned off on the AI page.
  - **One-time setup:** Google needs your own sign-in ID. In Google Cloud Console create a project, enable the **Gmail API** and **Google Calendar API**, set up the OAuth consent screen (External, add yourself as a test user), then create an **OAuth client ID → Desktop app** and paste the Client ID and secret when MyNotch asks. Access is read-only.
- **Theme presets** (Settings → Look → Theme): **Auto** (follows Windows light/dark and high contrast), **Black**, **Light**, **Translucent**, **Glass**, **Mica** and **High contrast**. Every page, card, button, dot and pop-up follows the theme. Tick *Use the theme's own accent color* to let each theme bring its own accent. Translucent, Glass and Mica look best with *Real blur* turned on. Add your own in `Themes.cs`.
- **New bar layout:** no logo. Left = activity (green status dot, or album art + equaliser while music plays), center = clock, right = 🔍 search, 🔔, camera/mic dots and battery (or timer / call time).
- **Line mode:** on the desktop the notch is the normal bar. When any app window is in front it shrinks to a thin line. Move the mouse to the very top edge above the line and it opens fully. Settings → *Line mode* (on/off, width, thickness).
- **Search:** click 🔍 or press **Alt + Space** (Ctrl + Alt + Space if Alt + Space is taken). Finds apps (Start menu), files and folders (Windows Search index, your user folder), Windows settings pages, does sums (`12*8`) and web search. ↑ ↓ move, Enter opens, Ctrl + Enter or right-click opens the file location, Esc closes. Settings → *Search*.


## Run it
1. Install the **.NET 8 SDK**: https://dotnet.microsoft.com/download (or Visual Studio 2022 with ".NET desktop development").
2. Unzip this folder, open a terminal inside it, and run:
   ```
   dotnet run
   ```
   Or open `MyNotch.csproj` in Visual Studio and press F5.
3. Hover over the top-center of your screen to open it.

## The look
- **Closed**, MyNotch is a slim near-black bar at the top of the screen: the **n** logo and "MyNotch" on the left, a green dot and the time in the middle, and the 🔔 bell (with a small accent dot when there's a new notification), the camera/mic dots and your battery on the right.
  - A running timer replaces the battery with the countdown (for example 🍅 18:42), plus a thin accent line along the bottom of the bar.
  - In a meeting it shows 🔴 and the call time, and the status dot turns red.
  - Volume, charging, low-battery and other pop-ups briefly widen the bar and take the place of the clock.
- **Open**, the same bar stays where it is (the battery is swapped for a ⚙ settings button), and the page area unfolds below it: the bar widens first, then the pages drop down with a little spring.

## Pages and dots
The open notch shows **one page at a time**:

| Dot | Page | What's on it |
|---|---|---|
| 1 | 🏠 Home | "Good morning / afternoon / evening.", date and time chips, weather, an **At a glance** card (your meeting, otherwise your timer, otherwise the latest notification) and 4 shortcuts (Focus, Music, Quick, Clipboard) |
| 2 | 🎵 Music | Big album art with a progress ring, title and artist, seek bar with times, ⏮ ▶ ⏭, 🔈 sound output, ⧉ mini player |
| 3 | ⏱ Timer | Big ring with the time and a READY / FOCUS / BREAK / STOPWATCH label, Start/Pause and Reset, and the 25m, 50m, 5m, 15m, 🍅 Focus (Pomodoro) and ⏱ Stopwatch buttons |
| 4 | ✦ AWS Quick and apps | The AWS Quick card (Open AWS Quick, or press Ctrl + Alt + Q) and your app buttons as tiles |
| 5 | 📋 Clipboard and files | Clipboard history (newest first, click to copy again, 🗑 Clear) and the file shelf |
| 6 | ⚙ System | Wi-Fi, Bluetooth, Focus, Dark mode, Mute and Sound tiles; CPU, memory and battery bars; which apps are using your camera or mic; hidden windows |

**Moving between pages**
- **Dots** at the bottom: the wide accent-colored dot is the page you're on. Hover a dot to see the page name; click it to jump there.
- **Mouse wheel** over the notch: scroll down for the next page, up for the previous one. Sideways touchpad scrolling works too. (Over the clipboard list or the file shelf, the wheel scrolls that list instead.)
- **Keyboard**: ← and → change pages, 1 to 6 jump to a page, **Esc** closes the notch. Opening the notch with the mouse gives it the keyboard; when it closes, the keyboard goes back to the app you were using.
- **Swipe**: drag left or right on an empty part of the page.

The notch remembers the last page you used and opens there next time. To always open on Home, tick **Notch settings → Pages → Always open on the Home page**. In the same section you can switch each page off; a page that's off also loses its dot.

The meeting controls (Mute, Camera, Leave) are pinned as a red banner at the top of whichever page is open. Notifications and alerts appear as a small pop at the bottom of the current page.

## Customize
| What | Where |
|---|---|
| Accent color, sizes, roundness, animation, pages, clock, weather city | **Notch settings** (⚙ in the notch, or right-click the tray icon) |
| Panel and card colors | `App.xaml` → `GlassBrush`, `CardBrush`, `LineBrush` (the accent comes from Settings) |
| Page layout | `MainWindow.xaml` (each page is a `StackPanel` named `HomePage`, `MusicPage`, `TimerPage`, `AppsPage`, `ClipPage`, `SystemPage`) |
| Page switching, dots, greeting | `MainWindow.Pages.cs` |

## Notes
- **Music** works with Spotify, YouTube in Edge/Chrome, Media Player, and any other app that shows up in the Windows media flyout.
- **Notifications**: Windows only lets *packaged* apps read other apps' notifications. If you see "access not allowed", package the app as MSIX (Visual Studio: add a *Windows Application Packaging Project*) and enable **Settings → Privacy → Notifications access**. Everything else works without packaging.

- **Weather** comes from Open-Meteo (free, no account) and refreshes every 15 minutes.
- **Clipboard history** stays in memory only and is cleared when you close the app.
- **Mini player**: click the 🎵/▶ app tiles on the AWS Quick page, or the ⧉ button on the Music page. Sign in once and your login is saved. **Hide** keeps the music playing; **Close** stops it. Drag the top bar to move it, and drag the corner to resize it. It needs the WebView2 Runtime, which is already on Windows 10 and 11 (if it's missing: https://go.microsoft.com/fwlink/p/?LinkId=2124703). The WebView2 package downloads automatically the first time you run `dotnet run`.

## Tray icon and auto-start
- Find the MyNotch icon by the taskbar clock (it may be under the ^ arrow). **Left-click** it to hide or show the notch. **Right-click** it for Mini player, **Start with Windows**, and **Quit**.
- To use your own icon, put a `MyNotch.ico` file next to MyNotch.exe.
- **Start with Windows** starts the .exe from wherever it is now, so turn it on from your final build:
  `dotnet publish -c Release -r win-x64 --self-contained false -o publish`, then run `publish\MyNotch.exe` and tick it there.

## AWS Quick
- The **Open AWS Quick** button on page 4, the ✦ Quick shortcut on Home, **Open AWS Quick** in the tray menu, and **Ctrl+Alt+Q** all open the AWS Quick desktop app.
- It finds the AWS Quick shortcut in your Start menu automatically. If it can't, enter the path in Notch settings → AWS Quick.

## Notch settings
Open it from the ⚙ button in the notch, or right-click the tray icon and choose **Notch settings…**. You can adjust the size, roundness, distance from the top, animation, panel opacity, accent color, clock format, weather city, which pages and parts appear, and the AWS Quick path. Changes preview live and are saved to `%LocalAppData%\MyNotch\settings.json`.

## Run without keeping a terminal open
Double-click **Install MyNotch.bat**. It builds the app into `%LocalAppData%\MyNotch\app`, adds Desktop and Start menu shortcuts, and starts it. After that you can close the terminal. Run it again whenever you get a new version of the code.

## Timer, toggles, pop-ups, app editor
- **Timer / Pomodoro**: 25m, 50m, 5m and 15m timers, 🍅 Focus (Pomodoro), and ⏱ stopwatch on the Timer page. Start with nothing picked begins a focus session. The closed bar shows the countdown and a thin progress line.
- **Quick toggles**: Wi-Fi, Bluetooth, Dark mode and Mute switch directly. Focus opens the Windows Do Not Disturb settings, because Windows doesn't let apps switch it directly. If Windows blocks the Wi-Fi or Bluetooth switch, the button opens its settings page instead.
- **Pop-ups**: the pill briefly widens to show volume changes, charger plugged in or unplugged, low battery, toggle changes and timer alerts.
- **App buttons**: add, remove, reorder and recolor them in Notch settings → App buttons.

## Displays and full screen
- **Choose a display**: Notch settings → Display → *Show the notch on*. "Main display" is your primary screen; Display 1, 2… are the others. Display scaling (125 %, 150 % …) is handled automatically.
- **Follow my mouse**: the notch jumps to whichever display your mouse is on.
- **Hide in full screen** (on by default): when a video, game or slideshow fills the screen the notch is on, the notch fades away, and comes back when you leave full screen. Normal maximised windows don't count.

## Music: seek bar and sound output
- The Music page has a **seek bar**. Drag it (or click anywhere on it) to jump to a part of the song. Some apps and websites don't allow seeking; then it simply won't move.
- The **🔈 button** lists your speakers and headphones, with a ✓ by the one in use. Click one to switch to it. This uses an unofficial Windows feature that sound-switcher apps also use; if it doesn't work on your PC, it opens Windows Sound settings instead.

## Camera and microphone dots
- A **green dot** on the notch means an app is using your camera; an **orange dot** means an app is using your microphone. Open the System page to see which apps. Turn it off in Notch settings → Privacy.
- It reads the same information Windows uses for its own privacy icons, and checks every 2 seconds.

## Hide windows in the notch (window stash)
- Drag any window by its title bar up to the notch. The notch lights up and says "Drop here to hide window". Let go over it and the window is hidden.
- Your hidden windows are listed on the System page (with their icon and title). Click one to bring it back.
- All hidden windows come back when you quit MyNotch (and even if it crashes, they come back the next time it starts). Notch settings → Window stash also has a **Bring back all hidden windows** button.
- Windows that run "as administrator" can't be hidden by MyNotch unless MyNotch also runs as administrator. Windows 11's own snap bar may also appear at the top while you drag; that's normal.

## Meeting controls
- When **Teams, Zoom or Google Meet** (in Chrome, Edge, Firefox, Brave…) is open **and your microphone is in use**, a red meeting banner appears at the top of the open notch with the call time, plus **Mute**, **Camera** and **Leave** buttons. The collapsed notch shows 🔴 and the call time.
- The buttons press the app's own shortcuts: Teams Ctrl+Shift+M / Ctrl+Shift+O / Ctrl+Shift+H, Zoom Alt+A / Alt+V / Alt+Q, Google Meet Ctrl+D / Ctrl+E. For Google Meet, **Open** just brings the Meet tab to the front (so you can't close the wrong tab by mistake); use the red button there to leave.
- These shortcuts can change when the apps update. Google Meet is only found while the Meet tab is the visible tab in its browser window.
- Turn it off in Notch settings → Meetings.

## Known limits of the new design
- WPF can't space letters out, so the small section labels are uppercase but not letter-spaced.
- Emoji show in the Windows symbol font (one color), as before.
- Windows sometimes blocks an app from taking the keyboard. If ← → don't work right away, click once inside the notch.

## Rizzit name and the song on the bar
- The bar now shows the **Rizzit** name with an "R" logo. (The program file and settings folder are still called MyNotch, so nothing breaks.)
- While a song plays, the closed bar shows the album art, song title, artist and a small moving equaliser instead of the clock and battery. Meetings and pop-up alerts still take over when they happen. When the song is paused, or you open the notch, the normal bar comes back. Turn it off in Settings: "Show the playing song on the closed bar".
- **Song bar controls:** hover over the song on the closed bar and ⏮ ⏸ ⏭ buttons replace the equaliser. When the song bar is showing, the notch waits a moment before opening, and doesn't open while your mouse is on the buttons. After you pause, the song stays on the bar for 15 seconds so you can press play again.

- **Minimise while an app opens:** when you open an app, AWS Quick, a file or the mini player from the notch, it closes straight away, shows "Opening …" on the bar, and won't pop open again until the app is on screen and you've moved your mouse away. You can turn this off in Settings.
