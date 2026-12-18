[English](README_EN.md) | 简体中文

# 开机第一屏美化

OPPO / 一加 / 真我 高通机型的 splash 分区开机画面合集，按主题以 GitHub Release 形式发布。主题不限于角色，也可以是任意图片或设计。

## 发布列表

每个 Release 对应一套主题，附件直接提供各机型的 `splash.img`，文件名标明品牌与型号（如 `oneplus13t.splash.img`），并附带替换后的开机 logo 与 fastboot 画面截图。

| 主题 | 版本 | 支持机型 | 发布页 |
| --- | --- | --- | --- |
| 户山香澄第一屏 | v1.0.0 | 20 款 OPPO / 一加 / 真我 高通机型 | [v1.0.0](../../releases/tag/v1.0.0) |
| 奶娃第一屏 | v1.1.0 | 20 款 OPPO / 一加 / 真我 高通机型 | [v1.1.0](../../releases/tag/v1.1.0) |
| 奶蛋第一屏 | v1.2.0 | 20 款 OPPO / 一加 / 真我 高通机型 | [v1.2.0](../../releases/tag/v1.2.0) |
| 奶鸡第一屏 | v1.3.0 | 20 款 OPPO / 一加 / 真我 高通机型 | [v1.3.0](../../releases/tag/v1.3.0) |

各版本附件文件名（命名规则相同）：

| 文件 | 机型 |
| --- | --- |
| `oppofindx7ultra.splash.img` | OPPO FindX7Ultra |
| `oppofindx8ultra.splash.img` | OPPO FindX8ultra |
| `oneplus11.splash.img` | 一加11 |
| `oneplus12.splash.img` | 一加12 |
| `oneplus13t.splash.img` | 一加13T |
| `oneplus13.splash.img` | 一加13 |
| `oneplus15t.splash.img` | 一加15T |
| `oneplus15.splash.img` | 一加15 |
| `oneplus16.splash.img` | 一加16 |
| `oneplusace3pro.splash.img` | 一加ace3Pro |
| `oneplusace3.splash.img` | 一加ace3 |
| `oneplusace5pro.splash.img` | 一加ace5Pro |
| `oneplusace5.splash.img` | 一加ace5 |
| `oneplusace6t.splash.img` | 一加ace6T |
| `oneplusace6.splash.img` | 一加ace6 |
| `oneplusturbo6.splash.img` | 一加turbo6 |
| `realmegt7pro.splash.img` | 真我GT7Pro |
| `realmegt8pro.splash.img` | 真我GT8Pro |
| `realmegt8.splash.img` | 真我GT8 |
| `realmeneo8.splash.img` | 真我neo8 |

## 适配说明

- 每套按各机型原厂 `splash.img` 生成，等比缩放、居中裁切，不拉伸。
- 只替换 `boot`（开机 logo）与 `fastboot` 画面，其余槽位保持原厂。

## 刷前注意

- 务必先备份自己原机的 splash 分区。A/B 机型（如 13T）分区名是 `splash_a` / `splash_b`，不是 `splash`；`splash_odm` 不要动。
- 已 root 可用 `dd` 备份与刷入，已解锁 BL 可尝试 `fastboot flash splash`。
- 真我机型的 `fastboot` 槽原为横幅，竖屏整图尚未实机验证，刷前请备份。
- 刷机有风险，因未备份或刷错造成的后果由使用者自行承担。

## 声明

原厂 `splash.img` 版权归 OPPO / OnePlus / Realme 各自所有；主题图片版权归原作者所有。本项目仅供个人玩机交流使用，禁止商用或二次售卖，转载请注明作者与出处。

作者：松坂有希 · GitHub [@matsuzaka-yuki](https://github.com/matsuzaka-yuki) · 酷安 @松坂有希
