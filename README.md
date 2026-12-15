# Fetchwave

A fast, modern download manager for Windows. It splits each file into up to 32 parallel connections, resumes after pauses, restarts and crashes, and can take over downloads from your browser.

## ⬇ Download

**[Download Fetchwave for Windows (64-bit)](https://github.com/Mohamed-Mossa/fetchwave-releases/releases/latest/download/Fetchwave-Setup.exe)**

This link always points to the newest version. Release notes, older versions and checksums are on the [Releases page](https://github.com/Mohamed-Mossa/fetchwave-releases/releases).

Requires Windows 10 or 11, 64-bit.

## Install

1. Run `Fetchwave-Setup.exe`.
2. Windows may show **"Windows protected your PC"**, because the installer isn't code-signed yet. Click **More info → Run anyway**.
3. Choose an install folder. The installer creates desktop and Start-menu shortcuts.

To uninstall, use **Settings → Apps → Installed apps → Fetchwave**. Your download list and settings stay in `%APPDATA%\Fetchwave`.

## Features

- **Fast**: up to 32 connections per file. When one finishes early, it takes over half of what another connection still has left.
- **Resume**: pause, close the app or restart your PC, and the download continues where it stopped. If the file changed on the server, it starts over instead of producing a broken file.
- **Reliable**: retries automatically after network errors, and works even with servers that only allow one connection.
- **Queue**: set how many files download at once, reorder by dragging, set speed limits for everything or for each file.
- **Browser extension**: Chrome, Edge, Brave, Vivaldi and Firefox hand their downloads to Fetchwave, including ones that need you to be logged in. A *Download file info* window lets you rename the file and choose where to save it first. You can also right-click a link → *Download with Fetchwave*.
- **Video grabber**: hover a video that plays a plain file (mp4, webm, mp3…) and click *Download with Fetchwave*, or pick it from the extension's *Media on this page* list. It doesn't work on YouTube or other protected/streamed video.
- **Clipboard**: copy a download link and Fetchwave offers to grab it.
- **Tidy**: files are sorted into Video, Music, Documents, Compressed, Programs and Images folders.
- **Stays out of the way**: runs in the tray with live speed, and notifies you when downloads finish. Dark and light themes.

## Browser extension

The extension comes with the app. In Fetchwave, open **Settings → Browser** and follow the steps there:

- **Chrome, Edge, Brave, Vivaldi**: open `chrome://extensions` (Edge: `edge://extensions`), turn on **Developer mode**, click **Load unpacked**, and pick the folder that the **Open extension folder** button shows you.
- **Firefox** (version 128 or newer): open `about:debugging` → **This Firefox** → **Load Temporary Add-on**, and pick `manifest.json` in the Firefox extension folder. Firefox removes temporary add-ons when it restarts.

The extension zips are also attached to each release.

## Verify your download

Every release lists the installer's SHA-256 checksum. To check it in PowerShell:

```powershell
Get-FileHash .\Fetchwave-Setup.exe -Algorithm SHA256
```

## Questions or problems?

[Open an issue](https://github.com/Mohamed-Mossa/fetchwave-releases/issues). Please include your Windows version and the log file at `%APPDATA%\Fetchwave\logs\fetchwave.log`.

---

Fetchwave downloads what web servers serve. It does not bypass DRM or other copy protection.
