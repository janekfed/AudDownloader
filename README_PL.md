# AudDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

**Od linku do filmu do pliku MP3 w 320 kb/s.**

AudDownloader zapisuje dźwięk z obsługiwanych linków do YouTube, rolek na Instagramie i filmów na Facebooku jako MP3. Skopiuj link i otwórz program, aby rozpocząć pobieranie.

[Pobierz AudDownloader](https://github.com/janekfed/AudDownloader/raw/refs/heads/main/AudDownloader_v1.7_Windows_x64_PL.zip)

## Szybki start

1. Pobierz [AudDownloader_v1.7_Windows_x64_PL.zip](https://github.com/janekfed/AudDownloader/raw/refs/heads/main/AudDownloader_v1.7_Windows_x64_PL.zip) i rozpakuj całe archiwum do folderu, w którym chcesz trzymać program.
2. Uruchom `Utwórz skrót z ikoną.cmd`. Plik utworzy skrót **AudDownloader** w folderze programu i na Pulpicie, po czym sam się usunie.
3. Skopiuj link do filmu i otwórz skrót. Program rozpocznie pracę automatycznie.
4. Jeśli aplikacja już czeka na link, skopiuj go i naciśnij **Enter** w oknie programu.

Gotowe pliki znajdziesz w `Pobrane\AudDownloader`. Program wykrywa bieżącą lokalizację folderu Pobrane, także po jego przeniesieniu.

## Okno aplikacji

![Podgląd polskiego okna AudDownloader](docs/screenshots/main-pl.png)

*Podgląd przygotowany na podstawie układu aplikacji.*

| Element | Co pokazuje |
| --- | --- |
| Status | Bieżący etap pracy lub prośbę o skopiowanie linku. |
| Pasek postępu | Trwającą pracę, a gdy da się ją zmierzyć, także postęp. |
| Przewijane szczegóły | Komunikaty z przebiegu działania i szczegóły błędów, które można skopiować. |

Okno zawsze używa ciemnego motywu. Po udanym zapisie program otwiera folder wyników i się zamyka. W razie błędu okno pozostaje otwarte z jego szczegółami.

## Plik MP3

AudDownloader pobiera dostępny dźwięk i zapisuje go w pliku MP3 stereo o stałej przepływności **320 kb/s CBR** i częstotliwości próbkowania **44,1 kHz**. Wersja 1.7 pokazuje postęp konwersji i zapisuje tagi ID3. Nazwa ma format „Wykonawca - Tytuł (Remix)”. Konfigurację opcjonalnego dopasowania Spotify opisuje README.txt w archiwum. Jeśli nazwa jest już zajęta, program dopisuje numer.

Przed zapisaniem wyniku program sprawdza kodek i przepływność oraz testuje dekodowanie początkowego fragmentu dźwięku. Konwersja odbywa się na Twoim komputerze. Jakość dźwięku zależy od nagrania źródłowego.

## Konfiguracja i wymagania

Windows 10 lub 11 z Windows PowerShell 5.1 i dostępem do internetu. Działający WinGet (Instalator aplikacji) jest potrzebny, jeśli brakuje narzędzia do pobierania.

Aplikacja korzysta z dostępnych instalacji [yt-dlp](https://github.com/yt-dlp/yt-dlp) oraz [FFmpeg z FFprobe](https://ffmpeg.org/). Brakujące pakiety instaluje przez WinGet. Przy obsłudze linku z YouTube doinstalowuje również [Deno](https://deno.com/), jeśli go brakuje.

Po rozpakowaniu ZIP pozostaw folder `AudDownloader_Data` obok pliku tworzącego skrót. Jeśli później przeniesiesz aplikację, uruchom wersjonowany plik CMD z folderu `AudDownloader_Data` w nowej lokalizacji, aby odświeżyć skróty.

Jeśli serwis wymaga zalogowania, możesz opcjonalnie umieścić plik cookies z własnej sesji w głównym folderze programu. Użyj nazwy `www.youtube.com_cookies.txt`, `www.instagram.com_cookies.txt` lub `www.facebook.com_cookies.txt`, zależnie od serwisu.

## Zgłaszanie problemów

Podaj wersję Windows, wersję AudDownloader, nazwę serwisu i szczegóły błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/AudDownloader/issues).

## ☕ Wsparcie

Jeśli AudDownloader jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
