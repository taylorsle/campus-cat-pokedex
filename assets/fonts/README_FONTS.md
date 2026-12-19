# 《校园猫图鉴》本地离线字体包说明 (assets/fonts)

由于云端沙盒环境处于离线隔离状态，无法直接从外部拉取完整的 3MB+ 原始 Google Fonts 字体包，我为你准备了**双重本地字体解决方案**：

## 1. 已内置立即可用的 2 款离线子集字体（已包含在本压缩包内）
- `CampusCatTitle-Subset.ttf`（336 KB）：离线标题中文字体子集，覆盖项目全部文字与常见校园词汇。
- `CampusCatHandwrite-Subset.ttf`（479 KB）：离线手写/衬线独白字体子集，断网状态下也能保证排版美观。

## 2. 一键获取原版 3 款开源手写字体完整 `.ttf` 文件
`index.html` 中已经为你写好了优先读取本地 `./assets/fonts/` 下原版字体的 `@font-face` 规则：
- **Windows 用户**：右键点击本目录下的 `download_fonts.ps1` -> 选择 **「使用 PowerShell 运行」**，脚本会自动把以下 3 个完整 `.ttf` 字体文件下载到本目录中。
- **手动直链下载**（下载后放入 `assets/fonts/` 文件夹即可自动生效）：
  1. **站酷快乐体 (`ZCOOLKuaiLe-Regular.ttf`)**：
     - 镜像直链：[ZCOOLKuaiLe-Regular.ttf (Tardix Google Fonts 镜像)](https://cdn.tardix.fr/google/fonts/src/commit/fe587180c05409e795623070d77d9808549c978f/ofl/zcoolkuaile)
     - 字体主页：[FontHubs ZCOOL KuaiLe 免费下载](https://www.fonthubs.com/fonts/zcool-kuaile)
  2. **马善政毛笔楷书 (`MaShanZheng-Regular.ttf`)**：
     - 镜像直链：[MaShanZheng-Regular.ttf (Tardix Google Fonts 镜像)](https://cdn.tardix.fr/google/fonts/src/commit/0e974a7ea2aab547b428a6c1fc1060de63cabef8/ofl/mashanzheng)
  3. **龙藏体 (`LongCang-Regular.ttf`)**：
     - 镜像直链：[LongCang-Regular.ttf (Tardix Google Fonts 镜像)](https://cdn.tardix.fr/google/fonts/src/commit/d418154a027e6871268562af036928614a2241b9/ofl/longcang)
