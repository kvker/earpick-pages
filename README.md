# EarPick — 3D 采耳 H5 小游戏（GitHub Pages 产物）

在线游玩：<https://kvker.github.io/earpick-pages/>

本仓库**只存放构建产物**（由源码仓库的 `VITE_SITE_URL=https://kvker.github.io/earpick-pages npm run build` 生成），请勿直接在此编辑源码。

- 3D 内窥镜耳道 + 外耳廓双视角，耳勺/镊子/棉签/鹅毛棒清理四类耳垢，WebAudio 实时合成 ASMR 音效
- 标题（4 客人 × 耳垢量 × 放松/60 秒挑战）→ 热敷 → 清理 → 音叉护理 → 1080×1080 前后对比证书
- 7 种语言（`?lang=ja/en/ko/zh-Hans/zh-Hant/th/vi`）、竖屏移动端优先、应用内浏览器提示、加载/WebGL 兜底
- 隐私政策：<https://kvker.github.io/earpick-pages/privacy.html>

## 目录

- `index.html` / `assets/`：构建产物（Vite，base `/earpick-pages/`）
- `privacy.html`：多语言隐私政策
- `og.png` / `apple-touch-icon.png` / favicon：分享与图标资产
- `robots.txt` / `sitemap.xml`：SEO
- `.nojekyll`：让 GitHub Pages 原样提供静态文件
