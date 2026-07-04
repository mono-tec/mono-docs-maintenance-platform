---
document_title: MonoMaint 内部設計書
dest: ./output/internal/MonoMaint_内部設計書_v1.0.0.pdf
---

<!-- 表紙 -->
<div class="cover">
  <div class="title">MonoMaint<br>内部設計書</div>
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

# 1. 本書の目的

本書は、MonoMaint のアーキテクチャ設計をもとに、実装に必要となる内部構造を定義する。

対象は以下とする。

- ソリューション構成
- プロジェクト構成
- フォルダ構成
- プラグイン構成
- 共通サービス
- 設定管理
- ログ管理
- 認証
- インストーラ
- テスト方針

本書では初期実装に必要な内部設計を整理し、詳細なクラス設計・データモデルについては実装の進行に合わせて更新する。

---

# 2. 基本方針

MonoMaint は、プラグイン式の保守管理プラットフォームとして構成する。

## 基本方針

- Host が共通基盤を提供する
- 機能は同梱プラグインとして実装する
- 初期版では外部DLLの動的ロードは行わない
- 設定は JSON ファイルで管理する
- データベースは使用しない
- UI は Navigation + Content 構成とする
- UnitTest は xUnit を採用する

---

# 3. ソリューション構成

MonoMaint は、以下の構成で管理する。

```text
Root
├── MonoMaint.sln
├── docs
├── installer
│   ├── windows
│   └── linux
├── src
│   ├── MonoMaint.Host
│   ├── MonoMaint.Abstractions
│   ├── MonoMaint.Core
│   ├── MonoMaint.Plugin.DiskMonitor
│   ├── MonoMaint.Plugin.LogViewer
│   ├── MonoMaint.Plugin.HealthDashboard
│   ├── MonoMaint.Plugin.Settings
│   └── MonoMaint.Tests
├── LICENSE
└── README.md
```

## 配置方針

|ディレクトリ|内容|
|---|---|
|docs|設計書・仕様書|
|installer|インストーラ関連|
|src|ソースコード|
|README|OSS説明|
|LICENSE|ライセンス|

---

# 4. プロジェクト構成

## 4.1 プロジェクト一覧

|プロジェクト|役割|
|---|---|
|MonoMaint.Host|Blazor Host|
|MonoMaint.Abstractions|Plugin共通IF|
|MonoMaint.Core|共通サービス|
|MonoMaint.Plugin.DiskMonitor|Disk Monitor|
|MonoMaint.Plugin.LogViewer|Log Viewer|
|MonoMaint.Plugin.HealthDashboard|Health Dashboard|
|MonoMaint.Plugin.Settings|Settings|
|MonoMaint.Tests|xUnit|

---

## 4.2 プロジェクト依存関係

```text
MonoMaint.Host
│
├── MonoMaint.Core
│
├── MonoMaint.Abstractions
│
├── MonoMaint.Plugin.DiskMonitor
├── MonoMaint.Plugin.LogViewer
├── MonoMaint.Plugin.HealthDashboard
└── MonoMaint.Plugin.Settings

Plugins
    │
    ├── MonoMaint.Core
    └── MonoMaint.Abstractions

Tests
    └── 各プロジェクト
```

Host が Plugin を参照することで初期版は同梱プラグイン方式とする。

---

# 5. フォルダ構成

## 5.1 Host

```text
MonoMaint.Host
├── Components
├── Extensions
├── Layout
├── Middleware
├── Pages
├── Properties
├── wwwroot
├── appsettings.json
└── Program.cs
```

### フォルダ説明

|フォルダ|役割|
|---|---|
|Components|共通Component|
|Extensions|DI登録・Middleware登録|
|Layout|MainLayout等|
|Middleware|Basic認証など|
|Pages|画面|
|wwwroot|CSS・JS・画像|

---

## 5.2 Core

```text
MonoMaint.Core
├── Configuration
├── Extensions
├── HealthChecks
├── Logging
├── Models
├── Options
├── Services
└── Utilities
```

|フォルダ|役割|
|---|---|
|Configuration|設定管理|
|Extensions|共通拡張|
|HealthChecks|Health処理|
|Logging|ログ処理|
|Models|共通Model|
|Options|Optionsクラス|
|Services|共通Service|
|Utilities|Utility|

---

## 5.3 Abstractions

```text
MonoMaint.Abstractions
├── BackgroundTasks
├── HealthChecks
├── Home
├── Navigation
├── Plugins
└── Settings
```

Plugin共通インターフェースを配置する。

Host・Plugin双方が参照する。

---

## 5.4 Plugin

各Pluginは同一構成とする。

```text
MonoMaint.Plugin.XXXX
├── Components
├── Extensions
├── Models
├── Options
├── Services
└── XXXXPlugin.cs
```

### フォルダ方針

|フォルダ|役割|
|---|---|
|Components|Blazor画面|
|Extensions|DI登録|
|Models|Plugin固有Model|
|Options|Plugin設定|
|Services|Plugin処理|

---

## 5.5 Tests

```text
MonoMaint.Tests
├── Core
├── HealthChecks
├── Plugins
├── Services
└── Utilities
```

xUnit により UnitTest を実装する。

---

# 6. プラグイン設計

## 6.1 基本方針

MonoMaint は、同梱プラグイン方式を採用する。

各プラグインは Host から参照され、起動時に DI コンテナへ登録される。

初期版では外部 DLL の動的読込は行わない。

将来的には NuGet パッケージおよび外部 DLL によるプラグイン拡張へ対応可能な構成とする。

---

## 6.2 プラグイン構成

```text
MonoMaint.Host
    │
    ├── PluginManager
    │
    ├── DiskMonitorPlugin
    ├── LogViewerPlugin
    ├── HealthDashboardPlugin
    └── SettingsPlugin
```

Host は PluginManager を介して各 Plugin を初期化する。

---

## 6.3 プラグインライフサイクル

```text
Host 起動
    │
Plugin生成
    │
ConfigureServices()
    │
ConfigurePlugin()
    │
Capability登録
    │
画面へ反映
```

---

## 6.4 Plugin Manager

Plugin Manager は、Host に組み込まれたプラグインを管理する。

### 責務

|機能|内容|
|---|---|
|Plugin登録|Host起動時に登録|
|Capability登録|Capabilityを集約|
|一覧取得|Plugin一覧取得|
|有効状態管理|Plugin有効状態管理|

初期版では全Pluginを有効とする。

---

# 7. Capability設計

## 7.1 Capability一覧

Plugin は必要な Capability のみ提供する。

|Capability|内容|
|---|---|
|Navigation|Navigation項目|
|Page|表示ページ|
|Home Card|Homeカード|
|Settings|設定カテゴリ|
|Health Check|Health情報|
|Background Task|定期処理|

CapabilityはPluginBuilderへ登録する。

---

## 7.2 Navigation

NavigationはPluginが登録する。

表示項目は以下を持つ。

|項目|内容|
|---|---|
|Id|識別子|
|Title|表示名称|
|Icon|Bootstrap Icons|
|Route|画面URL|
|Order|表示順|
|Visible|表示有無|

PluginManagerがOrder順にソートする。

---

## 7.3 Page

Pluginは画面(Component)を提供する。

HostはNavigationからRouteを取得し、Blazor標準Routingにより表示する。

---

## 7.4 Home Card

Home画面はPlugin一覧を表示するダッシュボードとする。

各PluginはHomeCardを登録する。

表示内容

- アイコン
- タイトル
- 説明
- 遷移先

Order順で表示する。

---

## 7.5 Settings

PluginはSettingsカテゴリを提供できる。

Settings画面はHostが集約して表示する。

カテゴリは以下を持つ。

|項目|内容|
|---|---|
|カテゴリ名|表示名称|
|アイコン|Bootstrap Icons|
|Component|表示Component|
|Order|表示順|

---

## 7.6 Health Check

PluginはHealthCheck Providerを提供できる。

Hostは全Providerを実行し、Dashboardへ表示する。

HealthStatusは以下とする。

|状態|内容|
|---|---|
|OK|正常|
|Warning|警告|
|Error|異常|
|Unknown|未判定|

---

## 7.7 Background Task

Background Taskは定期実行処理を提供する。

例

- Health Check
- Disk Monitor更新
- Plugin独自処理

OSS版では手動更新を基本とする。

---

# 8. Navigation設計

## 8.1 構成

```text
Navigation
├── Home
├── Disk Monitor
├── Log Viewer
├── Health Dashboard
└── Settings
```

Plugin登録順ではなくOrder順で表示する。

---

## 8.2 アイコン

アイコンはBootstrap Iconsを使用する。

例

|画面|Icon|
|---|---|
|Home|house|
|Disk|device-hdd|
|Logs|journal-text|
|Health|activity|
|Settings|gear|

---

## 8.3 遷移

Navigationクリック

↓

Route変更

↓

Content再描画

Hostは画面生成を行わず、

Blazor Routerへ委譲する。

---

# 9. Home設計

## 9.1 基本方針

Homeはダッシュボードとする。

Pluginから登録されたHomeCardを表示する。

---

## 9.2 表示内容

カード表示

```text
┌────────────────────┐

 Disk Monitor

 ディスク容量確認

[開く]

└────────────────────┘
```

---

## 9.3 表示順

Pluginが指定するOrder順で表示する。

---

# 10. Settings設計

## 10.1 構成

```text
Settings
├── General
├── Theme
├── Logging
├── Authentication
├── Health Check
└── Plugin Settings
```

---

## 10.2 読込順

Settings画面生成時

↓

Host設定

↓

Plugin設定

↓

画面生成

---

## 10.3 保存

設定はConfigurationService経由で保存する。

保存形式はJSONとする。

---

# 11. Health Dashboard設計

## 11.1 基本方針

Health DashboardはPluginが提供するHealth情報を一覧表示する。

---

## 11.2 OSS版

初期版では以下を対象とする。

- URL Check

---

## 11.3 将来追加

以下はPluginで追加可能とする。

- Ping
- Windows Service
- systemd
- PostgreSQL
- SQL Server
- Docker
- Kubernetes

---

## 11.4 更新

初期版

手動更新

派生版

設定間隔で自動更新


---

# 12. Configuration設計

## 12.1 基本方針

MonoMaint は .NET の Configuration Provider を利用して設定を管理する。

初期版ではデータベースを使用せず、設定は `appsettings.json` および環境変数で管理する。

---

## 12.2 設定優先順位

設定値は以下の優先順位で適用する。

|優先順位|設定ソース|用途|
|---|---|---|
|1|環境変数|クラウド・Docker・CI/CD・機密情報|
|2|appsettings.json|標準設定・ローカル開発|

同一キーが複数存在する場合は、優先順位の高い設定を採用する。

---

## 12.3 利用方針

### appsettings.json

- 標準設定
- ローカル開発
- インストーラで配置する初期設定

### 環境変数

- Azure App Service
- Docker
- Linux systemd
- GitHub Actions
- 認証情報などの機密情報

環境変数を利用することで、設定ファイルを変更せずに環境ごとの差分を切り替えられる。

---

## 12.4 Options設計

設定値は Options クラスへバインドして利用する。

各 Service は設定ソースを直接参照せず、Options または ConfigurationService を経由して設定値を取得する。

```text
appsettings.json
      │
環境変数
      │
      ▼
Configuration
      │
      ▼
Options
      │
      ▼
Service
```

## 12.5 想定設定項目

| 分類             | 内容               |
| -------------- | ---------------- |
| Application    | アプリケーション名、起動ページ  |
| Logging        | ログ出力先、保持日数、出力形式  |
| Authentication | Basic認証有効化、ユーザ情報 |
| Theme          | テーマCSS、標準色       |
| HealthCheck    | 定期実行有無、間隔、タイムアウト |
| Plugins        | 各Plugin固有設定      |

# 13. Logging設計
## 13.1 基本方針

MonoMaint は Serilog を利用してログを出力する。

ログ形式は JSON を基本とする。

Log Viewer は Serilog JSON ログを読み込み、画面表示用モデルへ変換する。

## 13.2 ログ出力先

### Windows

```
C:\ProgramData\MonoMaint\logs
```

### Linux

```
/var/log/monomaint
```

### Cloud

クラウド環境では、App Service のログ機能または標準出力への出力を利用する。

## 13.3 ログ分類

Log Viewer では、Application単位でログを分類できるようにする。

分類は以下の優先順位で判定する。

| 優先順位 | 判定方法                                    |
| ---- | --------------------------------------- |
| 1    | Serilog JSON内の Application / PluginName |
| 2    | ログファイル名                                 |
| 3    | Unknown                                 |

## 13.4 Log Viewer表示

Log Viewerでは以下を表示する。

| 項目          | 内容                       |
| ----------- | ------------------------ |
| 日時          | ログ出力日時                   |
| Level       | Info / Warning / Error 等 |
| Application | 出力元アプリケーションまたはPlugin     |
| Source      | 出力元カテゴリ                  |
| Message     | ログ本文                     |
| Exception   | 例外情報                     |

## 13.5 ページング

Log Viewer は 1ページ100件を基本とする。

大量ログを一括表示せず、ページングにより表示負荷を抑える。

# 14. 認証設計
## 14.1 基本方針

MonoMaint は、初期版では Basic 認証を採用する。

保守用途の軽量Webアプリケーションとして、利用者を限定することを目的とする。

## 14.2 認証方式
| 項目    | 内容                                |
| ----- | --------------------------------- |
| 認証方式  | Basic認証                           |
| 実装方式  | ASP.NET Core Middleware Extension |
| ユーザ情報 | 設定ファイルまたは環境変数                     |
| 認証対象  | MonoMaint 全体                      |
| 初期対象外 | ユーザ管理画面、ロール管理、多要素認証               |

## 14.3 設定項目
| 項目 | 内容 |
| --- | --- |
| Enabled | Basic認証を有効化するか |
| Username | 認証ユーザ名 |
| PasswordHash | 認証パスワードのハッシュ値 |
| Realm | Basic認証のRealm名 |

パスワードの平文保存は避ける。

実装時にはハッシュ値での管理を基本とする。

14.4 Extension構成

Basic認証は Extension として実装する。

Host 起動時に Middleware へ追加する。

```
ProProgram.cs
  ↓
UseMonoMaintBasicAuthentication()
  ↓
BasicAuthenticationMiddleware
  ↓
Request Authentication
```

想定配置は以下とする。

```
MonoMaint.Host
├── Extensions
│   └── BasicAuthenticationExtensions.cs
└── Middleware
    └── BasicAuthenticationMiddleware.cs
```

## 14.5 運用方針

- 初期版ではMonoMaint全体にBasic認証を適用する
- 認証情報は設定から読み込む
- 環境変数による上書きを可能とする
- 認証無効設定も可能とする
- 公開環境ではHTTPS利用を前提とする

# 15. Theme設計
## 15.1 基本方針

MonoMaint の画面配色は CSS 変数で管理する。

標準テーマはオレンジ基調とする。

## 15.2 CSS構成
```
wwwroot/css
├── app.css
└── theme.css
```
ファイル	内容
app.css	共通レイアウト、コンポーネントスタイル
theme.css	色定義、テーマ変数

## 15.3 テーマ差し替え

theme.css は導入環境や配布形態に応じて差し替え可能とする。

インストーラまたはデプロイ処理により、標準テーマ以外のCSSを配置できる構成とする。

15.4 CSS変数

例:

```css
:root {
  --mm-primary: #f97316;
  --mm-primary-dark: #c2410c;
  --mm-primary-light: #ffedd5;
  --mm-background: #ffffff;
  --mm-surface: #f8fafc;
  --mm-border: #e5e7eb;
  --mm-text: #1f2937;
}
```
コンポーネント内では固定色を直接指定せず、CSS変数を利用する。

# 16. Background Task設計
## 16.1 基本方針

Background Task は、定期実行が必要な処理を扱う。

初期版では、Health Check の定期実行を想定する。

## 16.2 対象処理
| 処理              | 内容         |
| --------------- | ---------- |
| Health Check    | URL等の状態確認  |
| Disk Monitor    | ディスク情報更新   |
| Log Maintenance | ログ整理       |
| Plugin Task     | Plugin独自処理 |

## 16.3 実行方式

OSS版では手動更新を基本とする。

定期実行は設定により有効化できる構成とする。

| 提供形態 | 初期方針      |
| ---- | --------- |
| OSS版 | 手動更新      |
| 派生版  | 設定により定期実行 |


## 16.4 実行間隔

Health Check の定期実行は 60分程度を想定する。

過度な監視頻度は対象機器やネットワーク負荷につながるため、短すぎる間隔は推奨しない。

# 17. インストーラ設計
## 17.1 基本方針

MonoMaint は、実行環境ごとにインストーラを分けて管理する。

インストーラ関連ファイルは installer 配下に配置する。

```text
installer
├── windows
│   └── inno-setup
└── linux
    └── debian
```

## 17.2 Windows向けインストーラ

Windows向けインストーラは Inno Setup を使用する。

| 項目    | 内容                                |
| ----- | --------------------------------- |
| 方式    | Inno Setup                        |
| 実行方式  | Windows Service                   |
| 本体配置先 | `C:\Program Files\MonoMaint`      |
| 設定配置先 | `C:\ProgramData\MonoMaint\config` |
| ログ配置先 | `C:\ProgramData\MonoMaint\logs`   |

## 17.3 Ubuntu向けインストーラ

Ubuntu向けには .deb パッケージを作成する。

| 項目        | 内容                   |
| --------- | -------------------- |
| 方式        | Debian package       |
| 実行方式      | systemd service      |
| Publish方式 | Self-contained       |
| Runtime   | linux-x64            |
| 本体配置先     | `/opt/monomaint`     |
| 設定配置先     | `/etc/monomaint`     |
| ログ配置先     | `/var/log/monomaint` |

## 17.4 .debパッケージ構成

```
package
├── DEBIAN
│   ├── control
│   ├── postinst
│   ├── prerm
│   └── postrm
├── opt
│   └── monomaint
│       └── publish files
└── etc
    ├── monomaint
    │   └── appsettings.json
    └── systemd
        └── system
            └── monomaint.service
```

## 17.5 systemdサービス

``` INI
[Unit]
Description=MonoMaint Service
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/monomaint
ExecStart=/opt/monomaint/MonoMaint.Host
Restart=always
RestartSec=5
Environment=DOTNET_ENVIRONMENT=Production

[Install]
WantedBy=multi-user.target
```

## 17.6 インストール時処理
| タイミング     | 処理                                  |
| --------- | ----------------------------------- |
| インストール後   | 実行権限付与、daemon-reload、サービス有効化、サービス開始 |
| アンインストール前 | サービス停止、サービス無効化                      |
| アンインストール後 | daemon-reload                       |

## 17.7 今後の拡張

- GitHub Actionsによる自動ビルド
- GitHub Releaseへのアップロード
- GPG署名付きパッケージ
- APTリポジトリ配布
- arm64対応
- logrotate対応
- systemd override対応

---

# 18. テスト設計

## 18.1 基本方針

MonoMaint では、UnitTest に xUnit を採用する。

UI自動テストは初期対象外とし、Controller、Service、Plugin などのロジック層を中心にテストを実施する。

---

## 18.2 テスト対象

|対象|内容|
|---|---|
|Plugin Manager|Plugin登録、Capability集約|
|Navigation Service|Navigation生成、表示順|
|Home Card Service|Homeカード生成|
|Settings Service|設定カテゴリ生成|
|Configuration Service|JSON読込・保存|
|Logging Service|ログ出力処理|
|Log Reader Service|Serilog JSON解析|
|Health Check Service|Health情報集約|
|Background Task|定期実行処理|

---

## 18.3 初期対象外

以下は初期リリースでは対象外とする。

|対象|理由|
|---|---|
|Blazor Component単体テスト|保守コストが高いため|
|UI自動テスト|初期段階では不要と判断|
|E2Eテスト|実装安定後に検討|

---

## 18.4 テストプロジェクト

```text
MonoMaint.Tests
├── Core
├── Plugins
├── Configuration
├── Logging
├── HealthChecks
└── Utilities
```

---

# 19. SBOM設計

## 19.1 基本方針

MonoMaint は、リリース時に Software Bill of Materials（SBOM）を生成する。

Host、本体ライブラリ、同梱Pluginおよび参照NuGetパッケージをSBOMへ含める。

---

## 19.2 管理対象

|対象|管理|
|---|---|
|Host|対象|
|Core|対象|
|Abstractions|対象|
|Plugin|対象|
|NuGet Package|対象|

---

## 19.3 利用目的

SBOM を生成する目的は以下とする。

- OSSライセンス管理
- ソフトウェア構成管理
- 脆弱性調査
- リリース成果物管理

---

# 20. 実装順序

MonoMaint は以下の順で実装を進める。

|順序|内容|
|---:|---|
|1|ソリューション作成|
|2|Host作成|
|3|Abstractions作成|
|4|Core作成|
|5|Plugin Manager作成|
|6|Navigation作成|
|7|Home画面作成|
|8|Settings画面作成|
|9|Configuration Service作成|
|10|Logging Service作成|
|11|Basic認証実装|
|12|Theme実装|
|13|Disk Monitor Plugin|
|14|Log Viewer Plugin|
|15|Health Dashboard Plugin|
|16|xUnit作成|
|17|Windows Installer|
|18|Ubuntu Installer|
|19|GitHub Actions|
|20|SBOM生成|

---

# 21. コーディング方針

## 21.1 命名規則

.NET の標準命名規則に従う。

|対象|規則|
|---|---|
|Class|PascalCase|
|Method|PascalCase|
|Property|PascalCase|
|Field|_camelCase|
|Local Variable|camelCase|
|Interface|I + PascalCase|

---

## 21.2 DI

サービスは Dependency Injection を利用する。

Service Locator パターンは採用しない。

---

## 21.3 非同期処理

I/O を伴う処理は `async / await` を利用する。

同期APIの乱用は避ける。

---

## 21.4 ログ

例外は必要に応じて Serilog へ出力する。

ログレベルは以下を基本とする。

|Level|用途|
|---|---|
|Information|通常ログ|
|Warning|警告|
|Error|例外・障害|
|Debug|開発用|

---

# 22. 今後の詳細化事項

以下は実装に合わせて順次更新する。

## Plugin

- Plugin Interface詳細
- Plugin Builder
- Plugin Capability追加

## Configuration

- appsettings.json形式
- Optionsクラス

## Logging

- Serilog設定
- ログ保持期間
- ローテーション

## Health

- URL Check
- Ping Check
- Windows Service
- systemd

## Authentication

- Password Hash方式
- Realm管理

## Theme

- CSS変数追加
- Dark Theme対応

## Installer

- Inno Setupスクリプト
- Debian Package
- GitHub Actions

## UnitTest

- テストケース一覧
- Mock設計

---

# 23. 関連設計書

|設計書|内容|
|---|---|
|概念設計書|プロジェクトの目的|
|基本設計書|システム概要|
|外部設計書|画面仕様|
|アーキテクチャ設計書|システム全体構成|

---

## 24. 設計書運用方針

本書は、実装開始時点で必要となる内部構成および実装方針を定義する。

データモデル、設定ファイル形式、詳細なクラス設計など、実装を通じて具体化される内容については、実装結果を反映しながら継続的に更新するものとする。

アーキテクチャおよびプロジェクト構成に影響する変更は、本書を更新した上で実装を行う。

# 25. 改訂履歴

|版数|改定日|内容|
|---|---|---|
|v1.0.0|2026-07-04|初版作成|