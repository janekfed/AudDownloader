# AudDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

Od linku do filmu do pliku MP3 w 320 kb/s.

AudDownloader to narzędzie dla systemu Windows, które zapisuje dźwięk z obsługiwanych linków do YouTube, rolek na Instagramie i filmów na Facebooku. Skopiuj link i uruchom program. AudDownloader zapisze plik MP3 i otworzy folder wyników.

[Pobierz AudDownloader](https://github.com/janekfed/AudDownloader/releases/latest)

## Szybki start

1. Pobierz `AudDownloader_v1.0_PL.zip` z sekcji **Assets** i rozpakuj całe archiwum.
2. Skopiuj link do filmu do schowka.
3. Uruchom `AudDownloader_v1.0_PL.cmd` z rozpakowanego folderu.
4. Jeśli program poprosi o link, skopiuj go i naciśnij **Enter**.

Gotowy plik MP3 znajdziesz w `Pobrane\AudDownloader`. Jeśli folder Pobrane został przeniesiony, program użyje jego aktualnej lokalizacji.

## Najważniejsze funkcje

- Uruchamianie pobierania na podstawie linku ze schowka.
- Zapis MP3 w jakości 320 kb/s CBR, stereo, 44,1 kHz.
- Automatyczne wykrywanie folderu Pobrane w systemie Windows.
- Automatyczne doinstalowywanie brakujących narzędzi przez WinGet.
- Otwieranie folderu wyników po zapisaniu pliku.
- Polska i angielska wersja programu.

## Jak działa program

AudDownloader odczytuje link ze schowka i sprawdza, czy potrzebne narzędzia są dostępne. Używa tych, które wykryje na komputerze. Jeśli brakuje yt-dlp, FFmpeg lub FFprobe, instaluje potrzebne pakiety przez WinGet. FFprobe jest częścią pakietu FFmpeg. Przy linku z YouTube program doinstalowuje również Deno, jeśli go brakuje.

Program pobiera dostępny dźwięk i konwertuje go do MP3. Po zapisaniu pliku otwiera folder wyników i się zamyka.

## Prywatność i jakość dźwięku

Konwersja odbywa się na Twoim komputerze. Program korzysta z internetu, aby pobrać materiał i brakujące narzędzia. Jeśli serwis wymaga zalogowania, możesz opcjonalnie dostarczyć plik cookies z własnej sesji.

Plik MP3 jest kodowany z przepływnością 320 kb/s. Jakość dźwięku zależy również od materiału źródłowego.

## Wymagania

- Windows 10 lub Windows 11.
- Windows PowerShell 5.1.
- Dostęp do internetu.
- Działający WinGet (Instalator aplikacji), jeśli brakuje któregoś z potrzebnych narzędzi.

## Oprogramowanie zewnętrzne

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) pobiera materiały z obsługiwanych linków.
- [FFmpeg i FFprobe](https://ffmpeg.org/) konwertują dźwięk i odczytują informacje o plikach multimedialnych.
- [Deno](https://deno.com/) zapewnia środowisko JavaScript używane przez yt-dlp przy obsłudze YouTube.

## Zgłaszanie problemów

Jeśli pobieranie się nie powiedzie, podaj wersję Windows, wersję AudDownloadera, nazwę serwisu i treść błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/AudDownloader/issues).
