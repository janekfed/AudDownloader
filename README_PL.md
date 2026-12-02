# AudDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

Od linku do filmu do pliku MP3 w 320 kb/s.

AudDownloader to narzędzie dla systemu Windows, które zapisuje dźwięk z obsługiwanych linków do YouTube, rolek na Instagramie i filmów na Facebooku. Skopiuj link i uruchom program. AudDownloader zapisze MP3 i otworzy folder wyników.

[Pobierz AudDownloader](https://github.com/janekfed/AudDownloader/releases/latest)

## Szybki start

1. Pobierz `AudDownloader_v1.1_PL.zip` z sekcji **Assets** i rozpakuj całe archiwum.
2. Skopiuj link do filmu do schowka.
3. Uruchom `AudDownloader_v1.1_PL.vbs`. Jeśli Windows blokuje VBS, uruchom `AudDownloader_v1.1_PL.cmd`.
4. Jeśli okno poprosi o link, skopiuj go i naciśnij **Enter**.

Pliki MP3 trafiają do `Pobrane\AudDownloader`. Jeśli folder Pobrane został przeniesiony, program użyje jego aktualnej lokalizacji.

## Najważniejsze funkcje

- Pobieranie na podstawie linku ze schowka.
- Zapis MP3 w 320 kb/s CBR, stereo, 44,1 kHz.
- Okno ze statusem, paskiem postępu i przewijanymi komunikatami.
- Automatyczne wykrywanie folderu Pobrane i doinstalowywanie brakujących narzędzi.
- Polska i angielska wersja programu.

## Jak działa program

Przed pobraniem AudDownloader sprawdza dostępność yt-dlp, FFmpeg i FFprobe. Używa wykrytych narzędzi, a brakujące pakiety instaluje przez WinGet. FFprobe jest częścią pakietu FFmpeg. Przy linku z YouTube program doinstalowuje również Deno, jeśli go brakuje.

Program pobiera dostępny dźwięk i konwertuje go do MP3. Po zapisaniu pliku otwiera folder wyników i się zamyka. W razie błędu okno zostaje otwarte, żeby można było skopiować szczegóły.

## Prywatność i jakość dźwięku

Konwersja odbywa się na Twoim komputerze. Program korzysta z internetu, aby pobrać materiał i brakujące narzędzia. Jeśli serwis wymaga zalogowania, możesz opcjonalnie dostarczyć plik cookies z własnej sesji.

Plik MP3 jest kodowany z przepływnością 320 kb/s. Jakość dźwięku zależy od materiału źródłowego.

## Wymagania

- Windows 10 lub Windows 11 z Windows PowerShell 5.1.
- Dostęp do internetu.
- Działający WinGet (Instalator aplikacji), jeśli brakuje potrzebnego narzędzia.
- Windows Script Host do uruchomienia pliku VBS. Archiwum zawiera również plik startowy CMD.

## Oprogramowanie zewnętrzne

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) pobiera materiały z obsługiwanych linków.
- [FFmpeg i FFprobe](https://ffmpeg.org/) konwertują dźwięk i odczytują parametry materiału.
- [Deno](https://deno.com/) zapewnia środowisko JavaScript używane przez yt-dlp przy obsłudze YouTube.

## Zgłaszanie problemów

Jeśli pobieranie się nie powiedzie, podaj wersję Windows, wersję AudDownloadera, nazwę serwisu i szczegóły błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/AudDownloader/issues).

## ☕ Wsparcie

Jeśli AudDownloader jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
