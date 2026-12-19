# Campus Cats · 校园猫图鉴

2026 Qoder 高校创造力大赛（LifeHack 赛道）参赛作品 —— 一本同学共建的校园猫咪手账。

**在线体验（Qoder Sites）：** <https://campus-cat-pokedex-w52tjc6ohmk.qoder.zone>

![电脑端首页](docs/screenshots/pc.png)

![手机端预览](docs/screenshots/mobile.png)

## 作品简介

给校园里偶遇猫的同学一个「查档案、看近况、投照片」的共建图鉴站：打开就能翻到丧彪和伙伴们的实拍手账，也能把自己的目击和照片投进来。全站纯静态、无后端、无表单提交，运行时零外部请求，电脑端与手机端控制台 0 报错。

## 页面与交互

- **电脑端杂志风首页**：Campus Cats 主横幅、About Our Cat 档案区、语录卡与《校园猫咪 · 精选瞬间》相册。
- **手机端视觉风格**：点击导航「📱 手机端视觉风格」切换到手机壳内的《校园猫咪温柔日常》App 预览。
- **照片灯箱**：点击照片放大，按钮「← 上一张 / 下一张 →」或键盘方向键翻阅丧彪的 5 张实拍，`Esc` 关闭。
- **页内真实交互**：Gallery / Stories / 探索更多 / Join Us 等入口均为页内交互（相册灯箱、语录卡柔光高亮、滚动定位、联系邮箱复制弹窗）。
- **零外部依赖**：字体与图片全部本地自托管，无 Google Fonts、无 CDN、无第三方请求。

## 目录结构

```text
campus-cat-pokedex/
├── index.html                 # 单页站点（内联样式与脚本）
├── assets/
│   ├── favicon.svg
│   ├── fonts/                 # 自托管字体（woff2 / ttf 子集）与 OFL 许可
│   │   └── gf/licenses/       # 各开源字体 OFL 许可全文
│   └── images/                # 实拍图与手机端视觉素材（webp）
├── docs/screenshots/          # 电脑端 / 手机端预览截图
└── README.md
```

## 本地预览

直接双击打开 `index.html` 即可；也可以在目录内启动一个静态服务器：

```bash
python -m http.server 8765
```

然后访问 <http://localhost:8765>。

## 字体许可

页面所用字体均为 SIL Open Font License 1.1 授权的开源字体子集，许可全文随仓库分发：

- `assets/fonts/gf/licenses/`：Cormorant Garamond、Dancing Script、Long Cang、Ma Shan Zheng、Noto Sans SC、Noto Serif SC、Playfair Display、ZCOOL KuaiLe
- `assets/fonts/OFL-MaShanZheng.txt`、`assets/fonts/OFL-ZCOOLKuaiLe.txt`