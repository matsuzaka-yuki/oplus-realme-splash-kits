[English](README_EN.md) | 简体中文

# 开机第一屏美化

OPPO / 一加 / 真我 高通机型的 splash 分区开机画面合集，按主题以 GitHub Release 形式发布。主题不限于角色，也可以是任意图片或设计。

## 发布列表

每个 Release 对应一套主题，附带该主题替换后的开机 logo 与 fastboot 画面截图，文件名标注主题与分辨率。

| 主题 | 版本 | 支持机型 | 发布页 |
| --- | --- | --- | --- |
| 户山香澄第一屏 | v1.0.0 | 20 款 OPPO / 一加 / 真我 高通机型 | [v1.0.0](../../releases/tag/v1.0.0) |

- v1.0.0 套件附件：`kasumi-splash-all-devices-v1.0.0.zip`，包含 20 个机型目录（各含 `splash.img`）以及 `使用说明.txt`、`版权说明.txt`、`manifest.json`、`SHA256SUMS.txt`
- SHA256：`726bcec0cc9911a765914a22ce2a2ed757e1c285ad811ca620306eb03079937b`

## 适配说明

- 每套按各机型原厂 `splash.img` 生成，等比缩放、居中裁切，不拉伸。
- 只替换 `boot`（开机 logo）与 `fastboot` 画面，其余槽位保持原厂。
- v1.0.0 支持机型：OPPO Find X7 Ultra、Find X8 Ultra；一加 11、12、13、13T、15、15T、16、Ace 3、Ace 3 Pro、Ace 5、Ace 5 Pro、Ace 6、Ace 6T、Turbo 6；真我 GT7 Pro、GT8、GT8 Pro、Neo8。

## 刷前注意

- 务必先备份自己原机的 splash 分区。A/B 机型（如 13T）分区名是 `splash_a` / `splash_b`，不是 `splash`；`splash_odm` 不要动。
- 已 root 可用 `dd` 备份与刷入，已解锁 BL 可尝试 `fastboot flash splash`。
- 真我机型的 `fastboot` 槽原为横幅，竖屏整图尚未实机验证，刷前请备份。
- 刷机有风险，因未备份或刷错造成的后果由使用者自行承担。

## 声明

原厂 `splash.img` 版权归 OPPO / OnePlus / Realme 各自所有；主题图片版权归原作者所有。本项目仅供个人玩机交流使用，禁止商用或二次售卖，转载请注明作者与出处。

作者：松坂有希 · GitHub [@matsuzaka-yuki](https://github.com/matsuzaka-yuki) · 酷安 @松坂有希
