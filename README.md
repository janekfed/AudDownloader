# AudDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

**From a copied video link to an MP3 on your PC.**

AudDownloader is a Windows app that saves audio from videos as MP3 files at 320 kbps. Copy a link from YouTube, Instagram, or Facebook and launch the app. It downloads the available audio, converts it, and opens the results folder when it’s done.

[Download AudDownloader](https://github.com/janekfed/AudDownloader/releases/latest)

## Quick Start

1. Download `AudDownloader_v1.0_EN.zip` or `AudDownloader_v1.0_PL.zip` from **Assets** and extract the entire archive.
2. Copy the video link to your clipboard.
3. Run `AudDownloader_v1.0_EN.cmd` for English or `AudDownloader_v1.0_PL.cmd` for Polish.
4. The download starts automatically. If the clipboard has no valid link, copy one and press **Enter** in the app window.

MP3 files are saved in `Downloads\AudDownloader`. If you moved or redirected your Windows Downloads folder, the app creates the `AudDownloader` subfolder in its current location.

## Key Features

- Start automatically from a video link on the clipboard.
- Download audio from supported YouTube, Instagram Reels, and Facebook video links, including Facebook Watch.
- Save MP3 files at a constant 320 kbps, with stereo audio at 44.1 kHz.
- Name the file after the source title and include the artist in its tags when that information is available.
- Find the Windows Downloads folder automatically and preserve existing files by adding a number when a filename is already in use.
- Follow the download, conversion, and file checks in the console.
- Use the application in English or Polish.

## How It Works

AudDownloader uses yt-dlp to download the best available audio. FFmpeg encodes it as MP3. The app checks the format and bitrate with FFprobe and tests whether the audio can be decoded before saving the final file.

After saving, the app opens `Downloads\AudDownloader` and closes. If something fails, the window stays open so you can read the error. Working files, if available, are kept for troubleshooting.

## Privacy and Audio Quality

The app connects to the source site to download the audio. Conversion takes place on your computer, and the MP3 is saved locally.

The output bitrate is 320 kbps. The quality you hear still depends on the source recording.

## Requirements

- Windows 10 or Windows 11 with Windows PowerShell 5.1.
- Internet access.
- yt-dlp, FFmpeg with `libmp3lame`, and FFprobe available on PATH or beside the script.

## Third-Party Software

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) retrieves the audio and source metadata.
- [FFmpeg and FFprobe](https://ffmpeg.org/) encode and check the MP3.

## Feedback

If a download fails, include your Windows version, AudDownloader version, source site, and error text when [opening an issue](https://github.com/janekfed/AudDownloader/issues/new).
