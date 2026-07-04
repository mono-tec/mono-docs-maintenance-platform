---
dest: ./output/project-management/phase0-plan_v1.0.0.pdf
document_title: Web保守管理基盤_Phase0実施計画書
---

<!-- 表紙 -->
<div class="cover">
  <div class="title">Web保守管理基盤<BR>Phase0実施計画書</div>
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

# 1. 文書概要

本書は、Web保守管理基盤プロジェクトの
**Phase0（設計）** における実施計画を整理することを目的とする。

本フェーズでは、本プロジェクトの設計方針を整理し、以降の開発フェーズで共通利用する設計書およびプロジェクト計画を作成する。

# 2. フェーズ概要

| 項目 | 内容 |
|------|------|
| Phase | Phase0 |
| 名称 | 設計 |
| 目的 | 開発方針およびプロジェクト計画を策定する |
| 開始予定 | 2026-07 |
| 完了予定 | 2026-07 |

## 2.1 対象WBS

- MS-001～MS-005

## 2.2 リリース成果物

### 設計書

- 概念設計書
- 基本設計書
- 外部設計書（作成開始）
- 内部設計書（作成開始）

### プロジェクト管理

- プロジェクト計画書
- Phase0実施計画書
- GitHub Project作成
- GitHub Label作成
- GitHub Issue作成

### GitHub

- Phase0 Issueクローズ

---

# 3. プロジェクト体制

| 役割 | 担当 |
|--------|--------|
| プロジェクト責任者 | mono-tec |
| プロジェクトマネージャ | mono-tec |
| 設計担当 | mono-tec |
| ドキュメント作成 | mono-tec |
| AI設計支援 | ChatGPT |
| AIレビュー支援 | ChatGPT |

# 4. QCDS

## 4.1 Quality

- 概念設計完了
- 基本設計完了
- プロジェクト計画書作成
- フェーズ実施計画作成
- GitHub Project初期構築完了

---

## 4.2 Cost（費用）

### 人件費

| 区分 | 金額 |
|--------|--------:|
| --- | TBD |

### AI支援費

| 区分 | 金額 |
|--------|--------:|
| --- | TBD |

### インフラ費

| 区分 | 金額 |
|--------|--------:|
| --- | TBD |

### 諸経費

| 区分 | 金額 |
|--------|--------:|
| --- | TBD |

### プロジェクト総額

| 区分 | 金額 |
|------|------:|
| 人件費 | TBD |
| AI支援費 | TBD |
| インフラ費 | TBD |
| その他 | TBD |
| 合計 | TBD |

---

## 4.3 Scope

### 対象

- 概念設計
- 基本設計
- 外部設計
- 内部設計
- プロジェクト計画
- フェーズ実施計画
- GitHub Project初期構築
- GitHub Label定義
- GitHub Issue生成

### 対象外

- アプリケーション実装
- 動作確認
- Docker対応
- Terraform対応

# 5. スケジュール

```mermaid
gantt
title Phase0 設計
dateFormat YYYY-MM-DD

section 設計
MS-001 概念設計書 :a1, 2026-07-04,1d
MS-002 基本設計書 :a2, after a1,1d
MS-003 外部設計書 :a3, after a2,1d
MS-004 内部設計書 :a4, after a3,1d
MS-005 プロジェクト計画・フェーズ実施計画 :a5, after a4,1d

section 完了
Phase0 Release :milestone, after a5,0d
```

# 6. 改訂履歴

| 版数 | 改定日 | 内容 |
|------|---------|------|
| v1.0.0 | 2026-07-04 | 初版作成 |