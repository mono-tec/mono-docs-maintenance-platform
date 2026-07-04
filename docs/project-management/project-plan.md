---
document_title: Web保守管理基盤_プロジェクト計画書
dest: ./output/project-management/project-plan_v1.0.0.pdf
---

<!-- 表紙 -->
<div class="cover">
  <div class="title">Web保守管理基盤_<BR>プロジェクト計画書</div>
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

# 1. 本書の目的

本書は、Web保守管理基盤の開発計画を定義することを目的とする。

本プロジェクトでは、概念設計および基本設計をもとに、GitHub を利用したプロジェクト管理を実施する。

また、フェーズ実施計画および GitHub Issue と連携することで、設計から実装まで一貫した開発を行う。

実装した機能は必要に応じて随時 GitHub へ公開し、フェーズ単位で開発状況を管理する。

---

# 2. プロジェクト概要

本プロジェクトでは、Webブラウザから保守管理を行うための共通基盤をOSSとして構築する。

初期段階では以下の機能を対象とする。

- ディスク管理
- ログ確認
- ヘルスチェック

また、継続的な機能追加を考慮し、再利用性および保守性の高い構成を目指す。

---

# 3. プロジェクト方針

本プロジェクトでは、以下の流れで開発を行う。

```
概念設計
    ↓
基本設計
    ↓
外部設計
    ↓
内部設計
    ↓
プロジェクト計画
    ↓
フェーズ実施計画
    ↓
GitHub Issue
    ↓
実装
 ↕
テスト
 ↕
GitHub公開
```

各フェーズ終了時には成果物を確認し、レビュー後に次フェーズへ移行する。

---

# 4. WBS / スケジュール

本書では、プロジェクト全体のWBSを管理する。

各開発フェーズでは、本WBSを基にGitHub Issueを作成し、詳細な作業内容および進捗を管理する。

---

## 4.0 GitHub Labels

GitHub Issueの分類に使用するLabelを定義する。

| Name | Color | Description |
|------|--------|-------------------------------------------|
| phase:design | 6F42C1 | Design and project planning tasks |
| phase:environment | 0E8A16 | Development environment setup tasks |
| phase:integration | 1D76DB | System integration and external connectivity tasks |
| phase:release | C5DEF5 | Release and publishing tasks |

---

## 4.1 開発フェーズ

| Phase | Name | TargetWbs | Purpose | PlanFile |
|------|------|-----------|---------|----------|
| Phase0 | 設計 | MS-001～005 | プロジェクトの設計および開発計画を策定する | phase00.md |
| Phase1 | 基盤構築 | MS-006～009 | Web保守管理基盤の開発基盤を構築する | phase01.md |
| Phase2 | 保守機能実装 | MS-010～012 | 保守管理に必要な基本機能を実装する | phase02.md |
| Phase3 | 拡張基盤構築 | MS-013～015 | Plugin方式および共通基盤を構築する | phase03.md |
| Phase4 | 公開環境構築 | MS-016～019 | 公開および運用環境を構築する | phase04.md |

---

## 4.2 WBS一覧

※ WBSはプロジェクト全体の管理番号であり、GitHub Issuesおよび各フェーズ実行計画書と対応付けて管理する。

| 管理番号 | GitHub Label | 作業内容 | 期間目安 |
| ------ | -------------------- | -------------------------------- | ---: |
| MS-001 | phase:design | 概念設計書 | 0.5d |
| MS-002 | phase:design | 基本設計書 | 1.0d |
| MS-003 | phase:design | 外部設計書 | 1.0d |
| MS-004 | phase:design | 内部設計書 | 1.0d |
| MS-005 | phase:design | プロジェクト計画・フェーズ実施計画 | 1.0d |
| MS-006 | phase:environment | ソリューション作成 | 0.5d |
| MS-007 | phase:environment | Home画面 | 1.0d |
| MS-008 | phase:environment | 共通レイアウト | 1.0d |
| MS-009 | phase:environment | 認証基盤 | 1.0d |
| MS-010 | phase:integration | ディスク管理 | 2.0d |
| MS-011 | phase:integration | ログ確認 | 2.0d |
| MS-012 | phase:integration | ヘルスチェック | 2.0d |
| MS-013 | phase:integration | 共通処理 | 2.0d |
| MS-014 | phase:integration | 設定管理 | 1.0d |
| MS-015 | phase:integration | Plugin基盤 | 3.0d |
| MS-016 | phase:integration | Docker対応（任意） | 1.0d |
| MS-017 | phase:integration | GitHub Actions | 1.0d |
| MS-018 | phase:integration | Terraform対応（任意） | 2.0d |
| MS-019 | phase:integration | 公開環境構築 | 1.0d |

---

## 4.3 フェーズ締めIssue

各フェーズの完了確認、成果物レビュー、次フェーズへの移行判断、および公開コンテンツの作成要否を整理するため、フェーズごとに締めIssueを作成する。

なお、ソースコードは実装状況に応じて随時GitHubへ公開するものとし、本IssueではGitHub Release、ドキュメント公開、ブログ、動画などの公開要否を判断する。

| ID | Phase | タイトル |
|---|---|---|
| REL-000 | Phase0 | Phase0 リリース作業 |
| REL-001 | Phase1 | Phase1 リリース作業 |
| REL-002 | Phase2 | Phase2 リリース作業 |
| REL-003 | Phase3 | Phase3 リリース作業 |
| REL-004 | Phase4 | Phase4 リリース作業 |

---

# 5. 成果物

本プロジェクトでは、以下を成果物とする。

- ソースコード
- 設計書
- テスト成果物
- README
- リリースノート
- SBOM

成果物は実装状況に応じて随時 GitHub 上へ公開する。

---

# 6. 改訂履歴

| 版数 | 改定日 | 内容 |
|------|---------|------|
| v1.0.0 | 2026-07-04 | 初版作成 |