## Features

MyNotch is a notch for the top of your Windows screen. It stays slim and out of the way, and opens into a full island when you hover it.

### The bar and the island
- **Slim closed bar** with a status buddy, song art, clock, date, battery, camera/mic dots, timer, weather, CPU and Wi-Fi. You choose what goes on the left, centre and right.
- **Opens on hover, click, or hover with a delay.** Quick pass-throughs are ignored, and opening it does not take your keyboard from the app you are using.
- **Line mode:** when an app is in front, the bar shrinks to a thin line. Move the mouse to the top edge to open it.
- **Hide while an app is in front** (optional): the bar slides out of the screen and comes back on a middle-mouse-button hold at the top edge.
- **Multi-monitor support:** pick a display, or let it follow your mouse. It hides itself during full-screen video, games and slideshows.
- **Pages:** Home, Media, Alerts, Calendar, Shelf, Widgets, AI, Apps, Timer and System. Switch with the mouse wheel, arrow keys, number keys or by swiping.

### Music
- **Media player** with album art, a spinning vinyl, previous song and up-next tiles, a seek bar, shuffle, repeat and a volume slider.
- **Synced lyrics** from LRCLIB (free), cached on your PC.
- **Output switcher** to change between speakers and headphones.
- **Player pill** styles on Home and on the bar, which take their colour from the album art.
- **Mini player** for web music, including YT Music.
- Works with Spotify, YouTube in the browser, Media Player and any app that shows in the Windows media controls.

### AI
- **Ask AI from the notch** (Alt + A): ChatGPT, Claude, Gemini, Perplexity, a local model (Ollama), or any OpenAI-compatible service. Presets for Mistral, Groq, DeepSeek, OpenRouter, Together and xAI Grok.
- **API keys are stored in Windows Credential Manager**, never in a settings file.
- The AI can read your unread email subjects and today's calendar only if you allow it, and it asks first.

### Search and apps
- **Search** (Alt + Space) for apps, files, folders and Windows settings pages. It also does quick maths and web search.
- **App launcher** with real app icons. Add apps from your Start menu, or browse for any program, shortcut or file.
- **Google account** (read-only): unread Gmail, today's events, and new-email pop-ups.

### Widgets and buddies
- **Widgets** in four sizes: Flip clock, Weather, System rings, Ask AI, Screen time, App launcher, Network speed, Month calendar and more.
- **Desktop widgets** that sit on your wallpaper, with a drag-to-arrange layout editor and a lock.
- **Desktop buddies:** Cat, Plant, Jellyfish, Fish, Robot, Blob, Equalizer and Campfire. They dance to your music, calm down during focus timers, sleep at night, and look worried on low battery.

### Productivity tools
- **Focus timer:** Pomodoro, countdown timers and a stopwatch, with a progress line on the closed bar.
- **Quick tools on Home:** Screenshot, Snip region, Screen recording and Any file, all editable.
- **Clipboard history and file shelf:** drop files onto the notch to keep them handy.
- **Window stash:** drag a window up to the notch to hide it, and bring it back from the System page.
- **Alerts page** for your recent Windows notifications, grouped by app, with an "Ask AI" option to help you reply.
- **Quick toggles:** Wi-Fi, Bluetooth, Dark mode and Mute.
- **Camera and microphone dots** show which apps are using them. It reads what Windows reports and records nothing.
- **Screen time** counted locally on your PC.

### Look and feel
- **Themes:** Auto, Black, Light, Translucent, Glass, Soft glass, Mica and High contrast.
- **Smooth animations** with Reduce motion and animation speed settings.
- **Full settings window** with search, plus a live preview of the bar.

### Install and privacy
- **Per-user installer** that needs no administrator rights, plus a build-from-source option (.NET 8).
- **Local first:** settings stay on your PC in `%LocalAppData%\MyNotch`.

### Good to know
- Built for Windows 11. Windows 10 is untested.
- Early build, so things may break.
- Not code-signed yet, so Windows SmartScreen may show a warning. Click **More info**, then **Run anyway**.
- Markets shows your symbols, but live prices are not connected yet.
- Reading other apps' notifications needs the MSIX build.

## Install

1. Download [**MyNotch-Setup-1.0.exe**](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/download/v1.0/MyNotch-Setup-1.0.exe) (or open the [release page](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/tag/v1.0)).
2. Double-click **MyNotch-Setup-1.0.exe**. It installs for you only, so it does not ask for administrator rights.
3. Tick **Start MyNotch when I sign in to Windows** if you want it every day.
4. Hover the top of your screen.

### "Windows protected your PC"

MyNotch is not code-signed yet, so Windows SmartScreen may show a blue box.
Click **More info**, then **Run anyway**. 

    certutil -hashfile MyNotch-Setup-1.0.exe SHA256

## Uninstall

Settings > Apps > Installed apps > MyNotch > Uninstall.
Your settings stay in `%LocalAppData%\MyNotch` until you delete that folder.


