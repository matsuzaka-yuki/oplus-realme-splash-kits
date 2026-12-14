English | [简体中文](README.md)

# First-Screen Splash Artwork

Splash partition boot artwork collection for OPPO / OnePlus / Realme Qualcomm devices, published as GitHub Releases by theme. Themes are not limited to characters — any artwork or design works.

## Releases

Each release is one theme and includes screenshots of the replaced boot logo and fastboot screen; file names state the theme and resolution.

| Theme | Version | Devices | Release |
| --- | --- | --- | --- |
| Kasumi Toyama First Screen | v1.0.0 | 20 OPPO / OnePlus / Realme Qualcomm devices | [v1.0.0](../../releases/tag/v1.0.0) |

- v1.0.0 kit attachment: `kasumi-splash-all-devices-v1.0.0.zip`, containing 20 device folders (each with `splash.img`) plus `使用说明.txt`, `版权说明.txt`, `manifest.json`, `SHA256SUMS.txt`
- SHA256: `726bcec0cc9911a765914a22ce2a2ed757e1c285ad811ca620306eb03079937b`

## Adaptation

- Every kit is generated from the device's stock `splash.img` with proportional scaling and center cropping, no stretching.
- Only `boot` (boot logo) and `fastboot` are replaced; all other slots stay stock.
- v1.0.0 devices: OPPO Find X7 Ultra, Find X8 Ultra; OnePlus 11, 12, 13, 13T, 15, 15T, 16, Ace 3, Ace 3 Pro, Ace 5, Ace 5 Pro, Ace 6, Ace 6T, Turbo 6; Realme GT7 Pro, GT8, GT8 Pro, Neo8.

## Before flashing

- Back up your stock splash partition first. A/B devices (e.g. 13T) use `splash_a` / `splash_b`, not `splash`; leave `splash_odm` alone.
- Rooted users can back up and flash with `dd`; unlocked bootloaders can try `fastboot flash splash`.
- On Realme devices the stock `fastboot` slot is a banner; the portrait full-screen replacement has not been verified on hardware yet, so back up first.
- Flashing is at your own risk; the author is not responsible for damage caused by skipping backups or flashing the wrong files.

## Notice

Stock `splash.img` copyright belongs to OPPO / OnePlus / Realme respectively; theme artwork copyright belongs to its original authors. This project is for personal enthusiast use only — no commercial use or resale, and please credit the author when reposting.

Author: 松坂有希 (Matsuzaka Yuki) · GitHub [@matsuzaka-yuki](https://github.com/matsuzaka-yuki) · Coolapk @松坂有希
