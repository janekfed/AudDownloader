# AudDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

**From a video link to a 320 kbps MP3.**

AudDownloader saves audio from supported YouTube, Instagram Reels, and Facebook links as MP3 on Windows. Copy a video link and open the app to start.

[Download AudDownloader](https://github.com/janekfed/AudDownloader/raw/refs/heads/main/AudDownloader_v1.7_Windows_x64_EN.zip)

## Quick Start

1. Download [AudDownloader_v1.7_Windows_x64_EN.zip](https://github.com/janekfed/AudDownloader/raw/refs/heads/main/AudDownloader_v1.7_Windows_x64_EN.zip) and extract the entire archive into the folder where you want to keep the app.
2. Run `Create shortcut with icon.cmd`. It creates an **AudDownloader** shortcut in the app folder and on the Desktop, then removes itself.
3. Copy a video link and open the shortcut. Processing starts automatically.
4. If the app is already waiting for a link, copy the link and press **Enter** in the window.

Results appear in `Downloads\AudDownloader`. The app uses the current location of your Windows Downloads folder, including if you’ve moved it.

## Desktop Window

![AudDownloader desktop window preview in English](docs/screenshots/main-en.png)

*Illustrative preview based on the application layout.*

| What you see | What it shows |
| --- | --- |
| Status | The current stage or a prompt to copy a link. |
| Progress bar | Activity and progress when measurable. |
| Scrollable details | Processing messages and error details you can copy. |

The window always uses a dark theme. It closes after a successful run and opens the results folder. If processing fails, the window stays open so you can read the error.

## MP3 Output

AudDownloader downloads the available audio and encodes a stereo MP3 at **320 kbps CBR** and **44.1 kHz**. Version 1.7 shows encoding progress and writes ID3 tags. Files use the format “Artist - Title (Remix)”. See README.txt in the archive for optional Spotify matching. If the name is already in use, the app adds a number.

Before publishing the file, the app checks its codec and bitrate and tests the start of the audio for decoding errors. Audio conversion runs locally. Sound quality depends on the source.

## Setup and Requirements

Windows 10 or 11 with Windows PowerShell 5.1 and internet access. A working WinGet installation (App Installer) is needed if a download tool is missing.

The app uses installed copies of [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg with FFprobe](https://ffmpeg.org/) when available. It installs missing packages through WinGet, including [Deno](https://deno.com/) if needed for a YouTube link.

Keep the `AudDownloader_Data` folder next to the shortcut setup file when you extract the ZIP. If you move the app later, run the versioned CMD file inside `AudDownloader_Data` from the new location to refresh the shortcuts.

If a service requires sign-in, you can optionally place a cookies file from your own session in the main app folder. Use `www.youtube.com_cookies.txt`, `www.instagram.com_cookies.txt`, or `www.facebook.com_cookies.txt` as appropriate.

## Feedback

Include your Windows version, the AudDownloader version, the service name, and the error details when [opening an issue](https://github.com/janekfed/AudDownloader/issues).

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
