---
document_title: UI_MonoMaint 画面構成図
dest: ./output/ui/UI_screen_structure_v1.0.0.pdf
---

<!-- 表紙 -->
<div class="cover">
  <div class="title">UI_MonoMaint<br> 画面構成図</div>
  <div class="version">v1.0.0</div>
  <div class="date">2026-07-04</div>
  <div class="logo">

<img
  src="/docs/_shared-images/mono-template.png"
  alt="mono-template"
  width="140"
/>

  </div>
  <div class="copyright">
    © mono-tec Dev
  </div>
</div>

<div class="page-break"></div>

<!-- omit from toc -->

# 1. 概要

MonoMaint は、Navigation を中心とした画面構成を採用する。

利用者は Navigation から各機能を選択し、Content 領域に画面を表示する。

```text
MonoMaint
│
├── Home
│
├── Disk Monitor
│
├── Log Viewer
│
├── Health Dashboard
│
├── Settings
│   ├── General
│   ├── Theme
│   ├── Logging
│   ├── Health Check
│   ├── Disk Monitor
│   ├── Log Viewer
│   └── Plugin Settings
│
└── Plugins
    ├── Navigation
    ├── Content
    ├── Home Card
    ├── Health Check
    └── Settings
```

## 備考

- 各画面は Navigation から直接表示する。
- Content 領域には Navigation で選択した画面を表示する。
- Plugin は Navigation、Settings、Health Dashboard、Home へ機能を提供できる。
- 詳細な画面仕様は各 UI 設計書を参照する。

# 2. 改訂履歴

| 版数     | 改定日        | 内容   |
| ------ | ---------- | ---- |
| v1.0.0 | 2026-07-04 | 初版作成 |

