# Clip Studio

**Turn long class recordings into short vertical clips** for Reels, Shorts and TikTok. Pick a class,
choose how many clips and how long, and Clip Studio finds the best moments, frames them, adds Bangla captions and exports
MP4s, sorted into folders by **program** and **subject**. Everything runs on your own computer.

[![Latest release](https://img.shields.io/github/v/release/cm-ops-gmail/cm-ops-gmail-clip-studio-releases?label=latest)](https://github.com/cm-ops-gmail/cm-ops-gmail-clip-studio-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/cm-ops-gmail/cm-ops-gmail-clip-studio-releases/total?label=downloads)](https://github.com/cm-ops-gmail/cm-ops-gmail-clip-studio-releases/releases/latest)

---

## Install

| I use | Download (always the newest version) |
| --- | --- |
| **Windows 10 / 11** (64-bit) | [Clip-Studio-Windows-Setup.exe](https://github.com/cm-ops-gmail/cm-ops-gmail-clip-studio-releases/releases/latest/download/Clip-Studio-Windows-Setup.exe) |
| **Mac, Apple Silicon** (M1, M2, M3, M4) | [Clip-Studio-Mac.dmg](https://github.com/cm-ops-gmail/cm-ops-gmail-clip-studio-releases/releases/latest/download/Clip-Studio-Mac.dmg) |

The links above always give the **newest** version. All versions are on the [Releases page](https://github.com/cm-ops-gmail/cm-ops-gmail-clip-studio-releases/releases).

Not sure which Mac you have? Apple menu → **About This Mac**. It must say *Chip: Apple M…*. Macs with an *Intel* processor
are not supported.

> **Download not starting in your browser?** Open the [release page](https://github.com/cm-ops-gmail/cm-ops-gmail-clip-studio-releases/releases/latest) and click the file under *Assets*, or use Terminal:
> `curl -L -o ~/Downloads/Clip-Studio.dmg https://github.com/cm-ops-gmail/cm-ops-gmail-clip-studio-releases/releases/latest/download/Clip-Studio-Mac.dmg`
> The files are about 230 MB, so the download can take a few minutes.

### First launch (one-time warning)

The app is **unsigned**, so your system blocks it the first time. This is expected.

**Windows**
1. Run `Clip-Studio-Windows-Setup.exe` (no admin password needed).
2. On the blue "Windows protected your PC" screen click **More info → Run anyway**.
3. Clip Studio opens by itself when the setup finishes, and is in the Start menu and on the desktop.

**Mac** — newer macOS versions often show *"Clip Studio is damaged and can't be opened"* or *"cannot be verified"* and may
not offer an **Open Anyway** button. Use this exact method, it always works:

1. Open the downloaded `.dmg` and drag **Clip Studio** into **Applications**.
2. Open **Terminal** (press `⌘ + Space`, type `Terminal`, press Enter).
3. Paste this line and press Enter:
   ```bash
   xattr -cr "/Applications/Clip Studio.app"
   ```
4. Open **Clip Studio** from Applications as normal. You only do this once.

(That command removes the "downloaded from the internet" flag macOS puts on the file. It does nothing else.)

**Or install everything from Terminal in one go** (no warning at all, because the file never gets the flag):
```bash
curl -L -o ~/Downloads/Clip-Studio.dmg https://github.com/cm-ops-gmail/cm-ops-gmail-clip-studio-releases/releases/latest/download/Clip-Studio-Mac.dmg
hdiutil attach ~/Downloads/Clip-Studio.dmg -nobrowse -quiet
cp -R "/Volumes/Clip Studio/Clip Studio.app" /Applications/
hdiutil detach "/Volumes/Clip Studio" -quiet
xattr -cr "/Applications/Clip Studio.app"
open "/Applications/Clip Studio.app"
```

*If you do see the button:* try opening the app once, then go to **System Settings → Privacy & Security**, scroll to the
bottom and click **Open Anyway** (it only appears for about an hour after a blocked attempt).

### Updating

When a new version is out, a bar appears at the bottom of the app. Click **Update now**: Clip Studio downloads the new
version, installs it and restarts by itself. Nothing downloads or installs without your click, and your clips and settings
are kept.

> If anything goes wrong, the bar offers **Download manually**. Just install the newest file from above over the old app.

---

## Using Clip Studio

1. **Make clips** → paste your **token** and click **Sign in**, then load the
   classes for some dates and pick one. You can also paste a video link or upload a file.
2. Choose the number of clips, their length, the platform (Reels / Shorts / TikTok / YouTube), how the class fits the frame
   and the captions → **Start processing**. You can go to other pages or start another class meanwhile; processing keeps
   going in the background.
3. **My clips** → folders by **program → subject**. Watch, **Download**, **Edit**, or **Open folder** to see the files.
4. **Editor** → crop & zoom, text and logo, trim and speed, background music, captions and layout. **Export changes**
   replaces the clip with the new version.

The first clip downloads the speech-recognition model (a few hundred MB), so keep the internet on the first time.

### Optional extras

| | What it does | How |
| --- | --- | --- |
| **Claude editing** | Claude chooses the moments and writes titles and headlines, following your own instructions | **Settings** → paste your Claude API key, write your instructions, switch it on |
| **Ollama** (free, local) | Smarter moment picking and titles without any API key | Install [Ollama](https://ollama.com), then in Terminal: `ollama pull gemma3:4b` |
| **Background music** | Music under every clip | **Make clips → More options → Background music** |

### Where things are kept

| | macOS | Windows |
| --- | --- | --- |
| Clips sorted by program / subject | `~/Movies/Clip Studio` | `Videos\Clip Studio` |
| All clips, settings, speech models | `~/Library/Application Support/Clip Studio` | `%LOCALAPPDATA%\Clip Studio` |
| Log file (send it when reporting a problem) | `…/Clip Studio/clip-studio.log` | `…\Clip Studio\clip-studio.log` |

The sign-in token and the Claude key stay on this computer, in a private file that only your user account can read.

---

### Access password

Clip Studio asks for an access password the first time it opens on a computer. Ask the person who shared the app with you.

This page has the installers only. Clip Studio is built on [NeonClipping](https://github.com/iamajmeena/neonclipping) (AGPL-3.0); the source
is available on request from the team that shared the app.


Download counts for each file: [DOWNLOADS.md](DOWNLOADS.md) (updated every 6 hours).
