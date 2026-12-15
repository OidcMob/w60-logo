# w60.net logo 包（v7 定稿导出，2026-12-11）

手写一笔方向：红 W（朱红 #C8402A，与 .net 的点同色）+ 墨 #1A1A1A + 宣纸白 #F5F1E8，书写展开 + 光线从左到右横扫。

## 目录
- `svg-animated/` — 6 个自带 SMIL 动画的 SVG（纸面/墨底/单色标题版 + 图形标 + 描边红 W/黑 W）。用 `<img src="...">` 引用就会自己动，循环播放；不支持动画的查看器显示静态成品。标题版先显示完整标志再书写循环，图形标始终完整、只扫光。
- `svg-static/` — 同样 6 个变体的静态版，无动画，适合印刷、文档、需要安静的场合。
- `favicon/` — 图形标导出的 PNG：16/32/48（浏览器标签）、180（apple-touch-icon）、192/512（PWA/分享图）。

## 上站用法
```html
<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/favicon-16.png">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<!-- 页眉 logo（动态） -->
<img src="/w60-logo-paper.svg" alt="w60.net" width="220">
```

## 配色
- 墨 #1A1A1A / 宣纸白 #F5F1E8 / 朱红 #C8402A（墨底上朱红提亮为 #E4573D）/ 扫光金 #C9973F
