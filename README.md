<div align="center">

<img src="assets/icon.png" width="112" height="112" alt="Homelab - SmartTV">

# Homelab - SmartTV

**Back up, clean up and configure Android TV / Google TV over ADB.**

One Python script for your home network. It finds the TV, saves a scrubbed backup, lists the bloatware and disables only what you pick. Everything is reversible.

[![Release](https://img.shields.io/badge/version-0.1.0-0B1016?style=flat-square)](CHANGELOG.md)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-0B1016?style=flat-square&logo=python&logoColor=DCEFF8)
![No dependencies](https://img.shields.io/badge/dependencies-none-0B1016?style=flat-square)
[![MIT](https://img.shields.io/badge/license-MIT-0B1016?style=flat-square)](LICENSE)

[**Quick start**](#quick-start) &nbsp;·&nbsp; [**Docs**](#docs) &nbsp;·&nbsp; [Launcher](docs/launcher.md) &nbsp;·&nbsp; [Report an issue](https://github.com/0nskal/Homelab-SmartTV/issues)

**English** · [Polski](README.pl.md) · [Changelog](CHANGELOG.md)

<img src="assets/launcher.png" alt="The custom launcher: clock, weather and app tiles on a dark wave background" width="880">

</div>

## What it does

- **Scans the LAN** for the TV and connects over ADB. Android 11+ wireless debugging (pairing code and port) works too. `adb` is downloaded for you.
- **Backs up before anything else**: installed packages, settings and device info. MAC addresses and serial numbers are scrubbed from the files.
- **Lists bloatware candidates** per brand from `data/brands.json`. Nothing happens until you pass `--disable <package>`.
- **Disables, never deletes.** It uses `pm disable-user`, so `--enable <package>` brings the app back.
- **Optional launcher**: a small replacement for the home screen with a clock, weather, your apps and an optional Tuya lights tile. Build and install steps are in [docs/launcher.md](docs/launcher.md).
- **Two languages.** Script output and docs are in English and Polish (`--lang pl`).

## Supported devices

| Profile | System | ADB |
|---|---|---|
| `sony`, `philips`, `tcl`, `xiaomi` | Google TV / Android TV | yes |
| `tv-box` | Android TV / Google TV boxes (Mi Box, Shield, X96, Chromecast) | yes |
| `firetv` | Fire OS | yes |
| `hisense` | VIDAA or Google TV, depends on the model | partial |
| `samsung`, `lg`, `roku` | Tizen, webOS, Roku OS | no, the docs explain what you can do instead |
| `android-tv` | any other Android TV; use it when you do not know the brand | yes |

Run `python tv.py --list-profiles` for the current list.

## Quick start

You need Python 3.10+ and a TV on the same network with ADB debugging switched on ([how to enable it](docs/enable-adb.md)).

```bash
python tv.py --list-profiles                                      # brands and device types
python tv.py sony                                                 # scan, connect, back up, list candidates
python tv.py android-tv --ip 192.168.1.50 --name living-room      # skip the scan, name the device
python tv.py tv-box --pair 192.168.1.50:41234 123456              # Android 11+: one-time pairing
python tv.py tv-box --ip 192.168.1.50 --port 38123                # Android 11+: connect to the debugging port
python tv.py sony --ip 192.168.1.50 --disable com.vendor.demo     # disable one package
python tv.py sony --ip 192.168.1.50 --enable com.vendor.demo      # undo it
```

Start with the backup run and read the candidate list before you disable anything. Backups land in `devices/`, which is git-ignored.

## Docs

| Guide | What is inside |
|---|---|
| [Getting started](docs/getting-started.md) | from the first scan to the first clean-up |
| [Enable ADB](docs/enable-adb.md) | developer options, Android TV 9-10, Android 11+ wireless debugging, brands without ADB |
| [Debloat](docs/debloat.md) | what is safe to disable, disable vs uninstall, rollback, measuring speed |
| [Launcher](docs/launcher.md) | build, install, set as default, go back |
| [Troubleshooting](docs/troubleshooting.md) | unauthorized, offline, Wi-Fi, pairing, HOME button |
| [Privacy](docs/privacy.md) | what is scrubbed and what to check before sharing |

## Safety

- The backup is taken first. Never publish `devices/`.
- Disabling needs an explicit `--disable`, and `--enable` reverts it.
- Leave the system launcher, Google Play services and the Play Store alone unless you know how to roll back.
- Use it on your own devices, at your own risk.

## Contributing

The repository is public and `main` is protected, so every change comes as a pull request from your fork. A visible change (launcher, docs layout, icon) needs screenshots in the description, before and after if it already existed. If nothing visible changes, write `No UI change`. The title follows Conventional Commits. The full list, including the checks that run on every PR, is in [CONTRIBUTING.md](CONTRIBUTING.md); the rules for AI agents are in [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
