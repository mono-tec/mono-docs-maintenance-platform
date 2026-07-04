---
document_title: MonoMaint_アーキテクチャ設計方針
dest: ./output/architecture/MonoMaint_アーキテクチャ設計方針_v1.0.0.pdf
---

<!-- 表紙 -->
<div class="cover">
  <div class="title">MonoMaint<br>アーキテクチャ設計方針</div>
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

# 1. 基本方針

MonoMaint は、プラグイン式の保守管理プラットフォームとして構成する。

- Host 本体は共通基盤を提供する
- 個別機能は同梱プラグインとして提供する
- 初期版では外部DLL動的読込は行わない
- DBは使用せず、JSONファイルベースで管理する
- UIは Navigation + Content 構成とする

# 2. 技術スタック

| 項目        | 方針           | 採用理由                      |
| --------- | ------------ | ------------------------- |
| Framework | .NET 10 LTS  | 長期サポート版を採用するため            |
| UI        | Blazor       | .NETで統一したSPAを構築するため       |
| Hosting   | Kestrel      | 単体運用を前提とするため              |
| Logging   | Serilog JSON | 構造化ログを出力するため              |
| Test      | xUnit        | .NET標準的なUnitTest環境を採用するため |
| DB        | 使用しない        | 導入・保守を簡素化するため             |
| Plugin    | 同梱プラグイン      | 依存関係管理を簡素化するため            |
| SBOM      | 生成する         | ソフトウェア構成管理を行うため           |


# 3. 実行環境

|環境|実行方式|配布方式|
|---|---|---|
|Windows|Windows Service|インストーラ|
|Linux|systemd Service|パッケージ|
|クラウド|App Service|GitHub連携デプロイ|

初期構成では、Webサーバを別途立てず、Application Server 単体で動作させる。

# 4. 配置パス

## Windows

|種別|配置先|
|---|---|
|本体|`C:\Program Files\MonoMaint`|
|ログ|`C:\ProgramData\MonoMaint\logs`|
|設定|`C:\ProgramData\MonoMaint\config`|

## Linux

|種別|配置先|
|---|---|
|本体|`/opt/monomaint`|
|設定|`/etc/monomaint`|
|ログ|`/var/log/monomaint`|
|データ|`/var/lib/monomaint`|

# 5. 全体構成

```text
MonoMaint Host
├── UI Shell
│   ├── Navigation
│   ├── Content
│   └── Home
│
├── Plugin Manager
│   ├── Plugin Registration
│   └── Capability Aggregation
│
├── Configuration
│   └── JSON Settings
│
├── Logging
│   └── Serilog JSON
│
└── Included Plugins
    ├── Disk Monitor
    ├── Log Viewer
    ├── Health Dashboard
    └── Settings
```

# 6. Plugin Capability

各プラグインは、必要な Capability のみ提供する。

```text
Plugin
├── Navigation
├── Page
├── Home Card
├── Settings
├── Health Check
└── Background Task
```

# 7. Plugin 組み込み方針

初期版では、プラグインはアプリケーションに同梱する。

- 外部DLLの動的読み込みは行わない
- Host が起動時にDIへ登録する
- Plugin は共通インターフェースを参照する
- 同梱プラグインと依存関係は SBOM で明示する

将来的に NuGet 配布型や外部DLL型は検討可能とする。

# 8. データ管理方針

初期版ではデータベースを使用しない。

| 対象             | 保存方式         |
| -------------- | ------------ |
| 設定             | JSON         |
| ログ             | Serilog JSON |
| Health Check結果 | メモリまたはJSON   |
| プラグイン設定        | JSON         |
| キャッシュ          | メモリまたはJSON   |

DBを使わないことで、リリース・移行・インストールを簡素化する。

# 9. テーマ方針

標準テーマはオレンジ基調とする。

- CSS変数で配色を管理する
- 固定色をコンポーネントへ直接記述しない
- wwwroot/css/theme.css を差し替え可能にする
- 導入環境ごとにインストーラやデプロイ処理でテーマ変更可能とする

# 10. テスト方針

ユニットテストは xUnit を使用する。

| 対象             | 方針    |
| -------------- | ----- |
| Controller     | 対象    |
| Service        | 対象    |
| Plugin Manager | 対象    |
| Configuration  | 対象    |
| Health Check判定 | 対象    |
| UI自動テスト        | 初期対象外 |

# 11. 今後の方針

本書では、MonoMaint のシステム全体構成およびアーキテクチャ方針を定義した。

各コンポーネントのクラス構成、インターフェース、データモデルおよび処理フローについては、内部設計書で定義する。

# 12. 改訂履歴

| 版数     | 改定日        | 内容   |
| ------ | ---------- | ---- |
| v1.0.0 | 2026-07-04 | 初版作成 |
