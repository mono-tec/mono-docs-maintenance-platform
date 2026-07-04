---
document_title: UI_POLICY MonoMaint UI共通ポリシ
dest: ./output/ui/UI_policy_v1.0.0.pdf
---

<!-- 表紙 -->
<div class="cover">
  <div class="title">UI_POLICY MonoMaint<br>UI共通ポリシ</div>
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

# 1. 目的

本書は、MonoMaint の画面構成およびUI設計に関する共通方針を定義する。

各機能画面の詳細は個別の外部設計書で定義し、本書ではアプリケーション全体で共通となるレイアウト、Navigation、Content表示方針を定義する。

# 2. 基本レイアウト

MonoMaint は、以下の2領域を基本構成とする。

- Navigation
- Content

画面左側に Navigation を配置し、画面中央から右側に Content を配置する。

```text
+----------------------+--------------------------------+
| Navigation           | Content                        |
|                      |                                |
| - Dashboard          | 選択中の機能画面                |
| - Disk Monitor       |                                |
| - Log Viewer         |                                |
| - Health Check       |                                |
| - Settings           |                                |
+----------------------+--------------------------------+
```

# 3. Navigation 方針

Navigation は、利用可能な機能を一覧表示する領域とする。

利用者が Navigation の項目を選択すると、対応する機能画面を Content に表示する。

Navigation に表示する項目は、将来的にプラグインから追加できる構成とする。

各 Navigation 項目は、以下の情報を持つ。

- 表示名
- アイコン
- 表示順
- 表示対象画面
- 有効／無効状態

# 4. Content 表示方針

Content は、Navigation で選択された機能画面を表示する領域とする。

Content 自体は共通の表示枠として扱い、機能ごとの詳細な表示内容は個別の画面設計書で定義する。

# 5. プラグイン表示方針

MonoMaint では、Navigation と Content をプラグイン式に拡張可能な構成とする。

外部設計では、以下の方針のみを定義する。

プラグインは Navigation 項目を提供できる
プラグインは Content に表示する画面を提供できる
プラグインの登録方法、読み込み方式、描画方式は内部設計で定義する

# 6. テーマ方針

ベースカラーはオレンジ基調とする。

用途の目安は以下とする。

- Primary：オレンジ
- Background：白または淡色
- Text：黒または濃いグレー
- Border：薄いグレー
- Warning／Error：標準的な警告色を使用

## 6. デザインポリシ

### 6.1 テーマカラー

MonoMaint は、視認性と親しみやすさを考慮し、
オレンジをベースカラーとして採用する。

画面全体は明るくシンプルなデザインとし、
長時間の保守作業でも見やすい配色とする。

|項目|配色方針|
|----|---------|
|Primary|オレンジ|
|Secondary|ライトグレー|
|Background|ホワイト|
|Surface|ライトグレー|
|Border|薄いグレー|
|Text|ダークグレー|
|Success|グリーン|
|Warning|イエロー|
|Error|レッド|

※色コードは内部設計で決定する。

---

### 6.2 Navigation

Navigation は画面左側に固定表示する。

Navigation は以下の情報で構成する。

- アイコン
- メニュー名

アイコンは Blazor で一般的に利用される Bootstrap Icons を採用する。

例)

🏠 Dashboard

💾 Disk Monitor

📄 Log Viewer

❤ Health Check

⚙ Settings

※実際には Bootstrap Icons を利用する。

---

### 6.3 アイコンポリシ

各メニューには視認性向上のためアイコンを表示する。

使用するアイコンライブラリ

- Bootstrap Icons

命名例

|画面|Icon|
|----|----|
|Dashboard|house|
|Disk Monitor|device-hdd|
|Log Viewer|journal-text|
|Health Check|activity|
|Plugin|puzzle|
|Settings|gear|
|About|info-circle|

内部設計では、NavigationItem に Icon を保持するものとする。


# 7. 画面設計書との関係

本書では共通UI方針を定義する。

各画面の表示内容、操作、入力項目、表示項目は、以下の個別画面設計書で定義する。

- ui-0101-home.md
- ui-0102-disk-monitor.md
- ui-0103-log-viewer.md
- ui-0104-health-check.md
- ui-0105-settings.md


# 8. 改訂履歴

| 版数     | 改定日        | 内容   |
| ------ | ---------- | ---- |
| v1.0.0 | 2026-07-04 | 初版作成 |
