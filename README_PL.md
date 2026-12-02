# AudDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

**Od skopiowanego linku do pliku MP3 na komputerze.**

AudDownloader to aplikacja dla Windows, która zapisuje dźwięk z filmów jako MP3 320 kb/s. Skopiuj link z YouTube, Instagrama lub Facebooka i uruchom program. Aplikacja pobierze dostępny dźwięk, przekonwertuje go i otworzy folder wyników.

[Pobierz AudDownloader](https://github.com/janekfed/AudDownloader/releases/latest)

## Szybki start

1. Pobierz `AudDownloader_v1.0_PL.zip` lub `AudDownloader_v1.0_EN.zip` z sekcji **Assets** i rozpakuj całe archiwum.
2. Skopiuj link do filmu do schowka.
3. Uruchom `AudDownloader_v1.0_PL.cmd` dla wersji polskiej lub `AudDownloader_v1.0_EN.cmd` dla angielskiej.
4. Pobieranie rozpocznie się automatycznie. Jeśli w schowku brakuje poprawnego linku, skopiuj go i naciśnij **Enter** w oknie programu.

Pliki MP3 trafiają do `Pobrane\AudDownloader`. Jeśli systemowy folder Pobrane został przeniesiony lub przekierowany, aplikacja utworzy podfolder `AudDownloader` w jego aktualnej lokalizacji.

## Najważniejsze funkcje

- Automatyczny start po odczytaniu linku ze schowka.
- Pobieranie dźwięku z obsługiwanych linków do filmów z YouTube, rolek z Instagrama i filmów z Facebooka, w tym Facebook Watch.
- Zapis MP3 ze stałą przepływnością 320 kb/s, w stereo, z częstotliwością próbkowania 44,1 kHz.
- Nazwa pliku na podstawie tytułu materiału i zapis wykonawcy w tagach, jeśli jest podany.
- Automatyczne wykrywanie folderu Pobrane i ochrona istniejących plików przez dodanie numeru, gdy nazwa jest już zajęta.
- Informacje o pobieraniu, konwersji i sprawdzaniu pliku w konsoli.
- Polska i angielska wersja programu.

## Jak działa program

AudDownloader używa yt-dlp do pobrania dźwięku w najlepszej dostępnej jakości. FFmpeg koduje go do MP3. Przed zapisaniem wyniku program sprawdza format i przepływność za pomocą FFprobe oraz sprawdza, czy da się odczytać dźwięk.

Po zapisaniu pliku aplikacja otwiera `Pobrane\AudDownloader` i zamyka się. W razie błędu okno pozostaje otwarte z komunikatem. Jeśli powstały pliki robocze, program zachowuje je na potrzeby diagnostyki.

## Prywatność i jakość dźwięku

Aplikacja łączy się z serwisem źródłowym, aby pobrać dźwięk. Konwersja odbywa się na Twoim komputerze, a plik MP3 jest zapisywany lokalnie.

Plik wynikowy ma przepływność 320 kb/s. Jakość dźwięku nadal zależy od nagrania źródłowego.

## Wymagania

- Windows 10 lub Windows 11 z Windows PowerShell 5.1.
- Dostęp do internetu.
- yt-dlp, FFmpeg z `libmp3lame` i FFprobe dostępne w PATH lub obok skryptu.

## Oprogramowanie zewnętrzne

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) pobiera dźwięk i informacje o materiale.
- [FFmpeg i FFprobe](https://ffmpeg.org/) kodują i sprawdzają plik MP3.

## Zgłaszanie problemów

Jeśli pobieranie się nie powiedzie, podaj wersję Windows, wersję AudDownloadera, serwis źródłowy i treść błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/AudDownloader/issues/new).
