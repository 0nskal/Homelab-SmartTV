<div align="center">

<img src="assets/icon.png" width="112" height="112" alt="Homelab - SmartTV">

# Homelab - SmartTV

**Backup, porządki i konfiguracja Android TV / Google TV przez ADB.**

Jeden skrypt w Pythonie na domową sieć. Znajduje telewizor, robi backup z wyczyszczonymi danymi, pokazuje bloatware i wyłącza tylko to, co wybierzesz. Wszystko da się cofnąć.

[![Wersja](https://img.shields.io/badge/wersja-0.1.0-0B1016?style=flat-square)](CHANGELOG.md)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-0B1016?style=flat-square&logo=python&logoColor=DCEFF8)
![Bez zależności](https://img.shields.io/badge/zależności-brak-0B1016?style=flat-square)
[![MIT](https://img.shields.io/badge/licencja-MIT-0B1016?style=flat-square)](LICENSE)

[**Szybki start**](#szybki-start) &nbsp;·&nbsp; [**Dokumentacja**](#dokumentacja) &nbsp;·&nbsp; [Launcher](docs/launcher.md) &nbsp;·&nbsp; [Zgłoś błąd](https://github.com/0nskal/Homelab-SmartTV/issues)

[English](README.md) · **Polski** · [Historia zmian](CHANGELOG.md)

<img src="assets/launcher.png" alt="Własny launcher: zegar, pogoda i kafelki aplikacji na ciemnym tle z falą" width="880">

</div>

## Co robi

- **Skanuje sieć** w poszukiwaniu telewizora i łączy się przez ADB. Działa też bezprzewodowe debugowanie z Androida 11+ (kod parowania i port). `adb` pobiera się sam.
- **Najpierw backup**: zainstalowane pakiety, ustawienia i dane urządzenia. Adresy MAC i numery seryjne są usuwane z plików.
- **Pokazuje kandydatów na bloatware** dla danej marki z `data/brands.json`. Nic się nie dzieje, dopóki nie podasz `--disable <pakiet>`.
- **Wyłącza, nie kasuje.** Używa `pm disable-user`, więc `--enable <pakiet>` przywraca aplikację.
- **Opcjonalny launcher**: mały zamiennik ekranu głównego z zegarem, pogodą, Twoimi aplikacjami i opcjonalnym kafelkiem świateł Tuya. Budowa i instalacja: [docs/launcher.md](docs/launcher.md).
- **Dwa języki.** Komunikaty skryptu i dokumentacja po angielsku i po polsku (`--lang pl`).

## Obsługiwane urządzenia

| Profil | System | ADB |
|---|---|---|
| `sony`, `philips`, `tcl`, `xiaomi` | Google TV / Android TV | tak |
| `tv-box` | Boxy Android TV / Google TV (Mi Box, Shield, X96, Chromecast) | tak |
| `firetv` | Fire OS | tak |
| `hisense` | VIDAA albo Google TV, zależnie od modelu | częściowo |
| `samsung`, `lg`, `roku` | Tizen, webOS, Roku OS | nie, dokumentacja podpowiada, co zrobić zamiast |
| `android-tv` | każdy inny Android TV; użyj, gdy nie znasz marki | tak |

Aktualną listę da `python tv.py --list-profiles --lang pl`.

## Szybki start

Potrzebujesz Pythona 3.10+ i telewizora w tej samej sieci z włączonym debugowaniem ADB ([jak je włączyć](docs/enable-adb.md)).

```bash
python tv.py --list-profiles --lang pl                            # marki i typy urządzeń
python tv.py sony                                                 # skan, połączenie, backup, lista kandydatów
python tv.py android-tv --ip 192.168.1.50 --name salon            # bez skanowania, własna nazwa
python tv.py tv-box --pair 192.168.1.50:41234 123456              # Android 11+: jednorazowe parowanie
python tv.py tv-box --ip 192.168.1.50 --port 38123                # Android 11+: port debugowania
python tv.py sony --ip 192.168.1.50 --disable com.vendor.demo     # wyłącz jeden pakiet
python tv.py sony --ip 192.168.1.50 --enable com.vendor.demo      # cofnij
```

Zacznij od przebiegu z backupem i przeczytaj listę kandydatów, zanim cokolwiek wyłączysz. Backupy trafiają do `devices/`, które jest w `.gitignore`.

## Dokumentacja

Przewodniki są w `docs/`, każdy po angielsku i po polsku: [start](docs/getting-started.md), [włączanie ADB](docs/enable-adb.md), [odchudzanie](docs/debloat.md), [launcher](docs/launcher.md), [rozwiązywanie problemów](docs/troubleshooting.md), [prywatność](docs/privacy.md).

## Bezpieczeństwo

- Backup robi się przed zmianami. Nigdy nie publikuj `devices/`.
- Wyłączanie wymaga jawnego `--disable`, a `--enable` je cofa.
- Nie ruszaj launchera systemowego, usług Google Play ani Sklepu Play, jeśli nie wiesz, jak to cofnąć.
- Tylko na własnych urządzeniach, na własne ryzyko.

## Współtworzenie

Repozytorium jest publiczne, a `main` chroniony, więc każda zmiana przychodzi jako pull request z Twojego forka. Zmiana widoczna (launcher, układ dokumentacji, ikona) wymaga zrzutów ekranu w opisie, przed i po, jeśli coś już istniało. Gdy nic widocznego się nie zmienia, napisz `No UI change`. Tytuł w formacie Conventional Commits. Pełna lista razem z checkami, które ruszają przy każdym PR, jest w [CONTRIBUTING.md](CONTRIBUTING.md); zasady dla agentów AI w [AGENTS.md](AGENTS.md).

## Licencja

[MIT](LICENSE)
