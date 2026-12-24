# ThumbConsole downloads

ThumbConsole was called Avero before 24 December 2026.

ThumbConsole turns your Android phone into a control deck for your Windows PC: buttons for OBS, Spotify, macros, media keys and more.

Website: https://thumbconsole.pages.dev

## Beta 0.0.1

This is a **test version**. It will stop working when ThumbConsole launches on Google Play (and on 1 July 2027 at the latest).

You need both apps: the phone app to press buttons, the PC app to carry them out.

| File | For |
|---|---|
| `ThumbConsole-Android-0.0.1-beta.apk` | Android 8 or newer |
| `ThumbConsole-Setup-0.0.1.exe` | Windows 10 (2004 or newer) or 11, 64-bit |

Get them from the [latest release](https://github.com/thumbconsole/thumbconsole-downloads/releases/latest).

### Install on Android
1. Download the APK on your phone and open it.
2. Allow "Install unknown apps" for your browser when Android asks.
3. When the Google Play version comes out: back up your buttons (Settings), uninstall this beta, then install from Play.

### Install on Windows
1. Download `ThumbConsole-Setup-0.0.1.exe` and double-click it. No admin password needed.
2. Windows may say "Windows protected your PC" because the beta is not code-signed yet. Click **More info**, then **Run anyway**.
3. Follow the setup, then open ThumbConsole from the Start menu.
4. Allow ThumbConsole on **private networks** when Windows asks.

To uninstall: Settings > Apps > ThumbConsole > Uninstall.

### Check your download
Compare the file's SHA-256 with `SHA256SUMS.txt` in the release.
- Windows: `certutil -hashfile ThumbConsole-Setup-0.0.1.exe SHA256`
- macOS/Linux: `sha256sum <file>`

## Privacy
https://thumbconsole.pages.dev/privacy

Source code is private. This repository only holds the downloads.
