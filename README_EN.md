English | [简体中文](README.md)

# First-Screen Splash Artwork

Splash partition boot artwork collection for OPPO / OnePlus / Realme Qualcomm devices, published as GitHub Releases by theme. Themes are not limited to characters — any artwork or design works.

## Releases

Each release is one theme. Its assets are the per-device `splash.img` files, named by brand and model (e.g. `oneplus13t.splash.img`), plus screenshots of the replaced boot logo and fastboot screen.

| Theme | Version | Devices | Release |
| --- | --- | --- | --- |
| Kasumi Toyama First Screen | v1.0.0 | 20 OPPO / OnePlus / Realme Qualcomm devices | [v1.0.0](../../releases/tag/v1.0.0) |
| Naiwa First Screen | v1.1.0 | 20 OPPO / OnePlus / Realme Qualcomm devices | [v1.1.0](../../releases/tag/v1.1.0) |
| Naidan First Screen | v1.2.0 | 20 OPPO / OnePlus / Realme Qualcomm devices | [v1.2.0](../../releases/tag/v1.2.0) |
| Naiji First Screen | v1.3.0 | 20 OPPO / OnePlus / Realme Qualcomm devices | [v1.3.0](../../releases/tag/v1.3.0) |

Asset files (same naming for every release):

| File | Device |
| --- | --- |
| `oppofindx7ultra.splash.img` | OPPO FindX7Ultra |
| `oppofindx8ultra.splash.img` | OPPO FindX8ultra |
| `oneplus11.splash.img` | OnePlus 11 |
| `oneplus12.splash.img` | OnePlus 12 |
| `oneplus13t.splash.img` | OnePlus 13T |
| `oneplus13.splash.img` | OnePlus 13 |
| `oneplus15t.splash.img` | OnePlus 15T |
| `oneplus15.splash.img` | OnePlus 15 |
| `oneplus16.splash.img` | OnePlus 16 |
| `oneplusace3pro.splash.img` | OnePlus ace3Pro |
| `oneplusace3.splash.img` | OnePlus ace3 |
| `oneplusace5pro.splash.img` | OnePlus ace5Pro |
| `oneplusace5.splash.img` | OnePlus ace5 |
| `oneplusace6t.splash.img` | OnePlus ace6T |
| `oneplusace6.splash.img` | OnePlus ace6 |
| `oneplusturbo6.splash.img` | OnePlus turbo6 |
| `realmegt7pro.splash.img` | Realme GT7Pro |
| `realmegt8pro.splash.img` | Realme GT8Pro |
| `realmegt8.splash.img` | Realme GT8 |
| `realmeneo8.splash.img` | Realme neo8 |

## Adaptation

- Every kit is generated from the device's stock `splash.img` with proportional scaling and center cropping, no stretching.
- Only `boot` (boot logo) and `fastboot` are replaced; all other slots stay stock.

## Before flashing

- Back up your stock splash partition first. A/B devices (e.g. 13T) use `splash_a` / `splash_b`, not `splash`; leave `splash_odm` alone.
- Rooted users can back up and flash with `dd`; unlocked bootloaders can try `fastboot flash splash`.
- On Realme devices the stock `fastboot` slot is a banner; the portrait full-screen replacement has not been verified on hardware yet, so back up first.
- Flashing is at your own risk; the author is not responsible for damage caused by skipping backups or flashing the wrong files.

## Notice

Stock `splash.img` copyright belongs to OPPO / OnePlus / Realme respectively; theme artwork copyright belongs to its original authors. This project is for personal enthusiast use only — no commercial use or resale, and please credit the author when reposting.

Author: 松坂有希 (Matsuzaka Yuki) · GitHub [@matsuzaka-yuki](https://github.com/matsuzaka-yuki) · Coolapk @松坂有希
