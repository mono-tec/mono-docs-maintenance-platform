---
dest: ./output/project-management/phase1-plan_v1.0.0.pdf
document_title: Web保守管理基盤_Phase1実施計画書
---

<!-- 表紙 -->
<div class="cover">
  <div class="title">Web保守管理基盤<BR>Phase1実施計画書</div>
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
**Phase1（基盤構築）** における実施計画を整理することを目的とする。

本フェーズでは、Web保守管理基盤の開発基盤を構築し、以降の保守機能を追加できる状態を目標とする。

---

# 2. フェーズ概要

| 項目 | 内容 |
|------|------|
| Phase | Phase1 |
| 名称 | 基盤構築 |
| 目的 | Web保守管理基盤の開発基盤を構築する |
| 開始予定 | 2026-07 |
| 完了予定 | 2026-07 |

## 2.1 対象WBS

- MS-006～MS-009

## 2.2 リリース成果物

### 動作確認

- ソリューション作成完了
- Home画面表示確認
- 共通レイアウト表示確認
- 認証機能動作確認

### ドキュメント

- 外部設計書更新
- 内部設計書更新
- README更新

### GitHub

- Phase1 Issueクローズ

---

# 3. プロジェクト体制

| 役割 | 担当 |
|--------|--------|
| プロジェクト責任者 | mono-tec |
| プロジェクトマネージャ | mono-tec |
| 開発担当 | mono-tec |
| テスト担当 | mono-tec |
| ドキュメント作成 | mono-tec |
| AI設計支援 | ChatGPT |
| AIレビュー支援 | ChatGPT |

---

# 4. QCDS

## 4.1 Quality

- ソリューション作成完了
- Home画面完成
- 共通レイアウト完成
- 認証基盤完成
- テスト完了
- README更新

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

- ソリューション作成
- Home画面
- 共通レイアウト
- 認証基盤

### 対象外

- ディスク管理
- ログ確認
- ヘルスチェック
- Plugin基盤
- Docker対応
- Terraform対応

---

# 5. スケジュール

```mermaid
gantt
title Phase1 基盤構築
dateFormat YYYY-MM-DD

section 基盤構築
MS-006 ソリューション作成 :a1, 2026-07-07,1d
MS-007 Home画面 :a2, after a1,2d
MS-008 共通レイアウト :a3, after a2,2d
MS-009 認証基盤 :a4, after a3,2d

section 完了
Phase1 Release :milestone, after a4,0d
```

# 6. 改訂履歴

| 版数 | 改定日 | 内容 |
|------|---------|------|
| v1.0.0 | 2026-07-04 | 初版作成 |