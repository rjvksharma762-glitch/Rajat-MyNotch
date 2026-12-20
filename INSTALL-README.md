# MyNotch

A notch for the top of your Windows screen. It shows your song, your timer and your alerts. Hover it and it opens into music, AI, apps, widgets and tools.

> **Early build.** Made on a Windows 11 laptop. Things may break.

## Install

1. Download **MyNotch-Setup.exe** from the [latest release](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/latest) (direct link: [MyNotch-Setup.exe](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/latest/download/MyNotch-Setup.exe)).
2. Double-click it. It installs for you only, so it does not ask for administrator rights.
3. Tick **Start MyNotch when I sign in to Windows** if you want it every day.
4. Hover the top of your screen.

### "Windows protected your PC"

MyNotch is not code-signed yet, so Windows SmartScreen may show a blue box.
Click **More info**, then **Run anyway**. You can check the download is the one that was published by comparing its SHA-256 with [`MyNotch-Setup.sha256.txt`](https://github.com/rjvksharma762-glitch/Rajat-MyNotch/releases/latest/download/MyNotch-Setup.sha256.txt):

    certutil -hashfile MyNotch-Setup.exe SHA256

## Uninstall

Settings > Apps > Installed apps > MyNotch > Uninstall.
Your settings stay in `%LocalAppData%\MyNotch` until you delete that folder.

## Good to know

- Windows 11. Windows 10 is untested.
- AI keys are stored in Windows Credential Manager, not in a file.
- Camera and microphone dots read what Windows itself reports. Nothing is recorded.
- Markets shows your symbols, but live prices are not connected yet.
- Meeting buttons press each app's own shortcuts, which can change when the apps update.
