# AudDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

From a video link to a 320 kbps MP3.

AudDownloader is a Windows utility that saves audio from supported YouTube, Instagram Reels, and Facebook links as MP3 files. Copy a link and launch the app. It saves the MP3 and opens the results folder when it’s done.

[Download AudDownloader](https://github.com/janekfed/AudDownloader/releases/latest)

## Quick Start

1. Download `AudDownloader_v1.1_EN.zip` from **Assets** and extract the entire archive.
2. Copy the video link to your clipboard.
3. Run `AudDownloader_v1.1_EN.vbs`. If Windows blocks VBS, run `AudDownloader_v1.1_EN.cmd`.
4. If the window asks for a link, copy one and press **Enter**.

MP3 files are saved in `Downloads\AudDownloader`. If you’ve moved the Windows Downloads folder, the app uses its current location.

## Key Features

- Start from a link copied to the clipboard.
- Save MP3 audio at 320 kbps CBR, stereo, 44.1 kHz.
- Follow the status, progress bar, and scrollable details in the app window.
- Detect the Downloads folder and install missing tools automatically.
- Use the app in English or Polish.

## How It Works

AudDownloader checks for yt-dlp, FFmpeg, and FFprobe before downloading. It uses tools it finds and installs missing packages through WinGet. FFprobe comes with FFmpeg. For YouTube links, the app also installs Deno if it’s missing.

The app downloads the available audio and converts it to MP3. After saving the file, it opens the results folder and closes. If an error occurs, the window stays open so you can copy the details.

## Privacy and Audio Quality

Audio conversion runs on your computer. The app uses the internet to retrieve media and download missing tools. If a service requires sign-in, you can optionally supply a cookies file from your own session.

The MP3 is encoded at 320 kbps. Sound quality depends on the source audio.

## Requirements

- Windows 10 or Windows 11 with Windows PowerShell 5.1.
- Internet access.
- A working WinGet installation (App Installer) if a required tool is missing.
- Windows Script Host for the VBS launcher. The ZIP also includes a CMD launcher.

## Third-Party Software

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) retrieves media from supported links.
- [FFmpeg and FFprobe](https://ffmpeg.org/) convert audio and read media properties.
- [Deno](https://deno.com/) provides the JavaScript runtime used by yt-dlp for YouTube.

## Feedback

If a download fails, include your Windows version, AudDownloader version, the service you used, and the error details when [opening an issue](https://github.com/janekfed/AudDownloader/issues).

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
