# Stowarzyszenie Malwa Plus – kod strony

Kopia opublikowanej strony https://stowarzyszeniemalwaplus.framer.website/ (HTML, JS, CSS, obrazy, fonty), pobrana 7 grudnia 2026.

Strona jest zbudowana we Framerze. Framer nie eksportuje kodu źródłowego, więc to statyczna kopia tego, co serwuje opublikowana strona: zawiera skrypty Framera i odwołania do plików z katalogu `_zasoby/`. Zmiany treści i wyglądu robi się w projekcie Framera, nie tutaj.

## Uruchomienie lokalnie

```bash
python3 -m http.server 8000
```

Potem otwórz http://localhost:8000/. Strona musi być serwowana z głównego katalogu domeny (ścieżki zaczynają się od `/`), samo otwarcie `index.html` z dysku nie zadziała.

## Zawartość

- `index.html` – strona główna
- `unia-europejska/index.html` – podstrona „Projekty unijne”
- `_zasoby/` – skrypty, style, obrazy i fonty z serwerów Framera i Google Fonts
