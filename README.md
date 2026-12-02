# AudDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

From a video link to a 320 kbps MP3.

AudDownloader is a Windows utility that saves audio from supported YouTube, Instagram Reels, and Facebook links as MP3 files. Copy a link and launch the app. It saves the MP3 and opens the results folder when it’s done.

[Download AudDownloader](https://github.com/janekfed/AudDownloader/releases/latest)

## Quick Start

1. Download `AudDownloader_v1.0_EN.zip` from **Assets** and extract the entire archive.
2. Copy the video link to your clipboard.
3. Run `AudDownloader_v1.0_EN.cmd` from the extracted folder.
4. If the app asks for a link, copy one and press **Enter**.

Find your MP3 in `Downloads\AudDownloader`. If you’ve moved your Windows Downloads folder, the app uses its current location.

## Key Features

- Start from a link copied to the clipboard.
- Save MP3 audio at 320 kbps CBR, stereo, 44.1 kHz.
- Automatically detect the Windows Downloads folder.
- Install missing tools automatically through WinGet.
- Open the results folder after saving.
- Use the app in English or Polish.

## How It Works

AudDownloader reads the link from the clipboard and checks for the tools it needs. It reuses tools it finds. If yt-dlp, FFmpeg, or FFprobe is missing, it installs the required packages through WinGet. FFprobe comes with the FFmpeg package. For YouTube links, it also installs Deno if it’s missing.

The app downloads the available audio and converts it to MP3. After saving the file, it opens the results folder and closes.

## Privacy and Audio Quality

Audio conversion runs on your computer. The app uses the internet to retrieve media and download missing tools. If a service requires sign-in, you can optionally supply a cookies file from your own session.

The MP3 is encoded at 320 kbps. The sound quality still depends on the source audio.

## Requirements

- Windows 10 or Windows 11.
- Windows PowerShell 5.1.
- Internet access.
- A working WinGet installation (App Installer) when a required tool is missing.

## Third-Party Software

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) retrieves media from supported links.
- [FFmpeg and FFprobe](https://ffmpeg.org/) convert audio and read media information.
- [Deno](https://deno.com/) provides the JavaScript runtime used by yt-dlp for YouTube.

## Feedback

If a download fails, include your Windows version, AudDownloader version, the service you used, and the error message when [opening an issue](https://github.com/janekfed/AudDownloader/issues).
