# 🔒 Security Check ガイド

[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Last Updated](https://img.shields.io/badge/updated-2026--05--13-blue.svg)]()

GitHub Copilot Agentを活用した**AIベースのセキュリティチェックツール**です。事前定義されたチェックリストに基づき、対象プロジェクトのソースコードを分散Agent方式でチェックし、レポートを自動生成します。

> [!CAUTION]
> **本ツールはAI Agentによる一次スクリーニングです。**
> チェック結果はあくまでAIによる自動判定であり、誤検知・見落としが含まれる可能性があります。
> **必ず担当者が各項目の判定結果を確認・精査し、最終判断を行ってください。**

---

## 📋 目次

- [概要](#概要)
- [セットアップ](#セットアップ)
- [使い方](#使い方)
- [実行フロー](#実行フロー)
- [成果物](#成果物)
- [HTMLビューワ・レポート](#htmlビューワレポート)
- [SubAgent一覧](#subagent一覧)
- [ディレクトリ構成](#ディレクトリ構成)
- [FAQ・トラブルシューティング](#faqトラブルシューティング)
- [関連リンク](#関連リンク)

---

## 概要

### 🎯 実現できること

| カテゴリ | 内容 |
|---------|------|
| **WebAPチェック** | Webアプリケーション向けセキュリティ対策チェック（入力検証、認証、セッション等） |
| **Systemチェック** | システムインフラ向けセキュリティ対策チェック（サーバ、ネットワーク、運用等） |

### 対応チェックリスト

| チェックリスト | 原本バージョン | 項目数 | 用途 |
|--------------|---------------|--------|------|
| **WebAPセキュリティ対策チェックリスト** | v1.4.6 | 124項目 | Webアプリケーション向け |
| **システムセキュリティ対策チェックリスト** | v15.0.2 | 220項目 | システムインフラ向け |

> **汎用対応**: Python, TypeScript, Java, Go など様々な技術スタックのプロジェクトに対応しています。

### 他機能との関係

| 連携先 | 連携内容 |
|--------|---------|
| **AI-DLC Skills** | Construction フェーズの `aidlc-security-check` スキルから本ツールを活用可能 |
| **GitHub Projects連携** | チェック結果から Issue を作成し、Project で管理可能 |

---

## セットアップ

### 前提条件

- **VS Code** (1.106以上推奨)
- **GitHub Copilot** (Chat機能が有効であること)

### VS Code設定

以下の設定を **必ず** 有効化してください。この設定がないとSubAgent呼び出しが失敗します。

```json
{
  "chat.customAgentInSubagent.enabled": true
}
```

---

## 使い方

### Step 1: チェックの開始

VS CodeのCopilot Chatで、Orchestrator Agentを呼び出します。

1. Copilot Chatの入力欄に `@` を入力
2. ドロップダウンから対象のAgentを選択
3. メッセージを入力して送信

**WebAPチェックの場合：**

> ドロップダウンから **`webapp-security-check`** を選択し、以下のメッセージを送信

```
このプロジェクトのセキュリティチェックを実行してください
```

**Systemチェックの場合：**

> ドロップダウンから **`system-security-check`** を選択し、以下のメッセージを送信

```
このプロジェクトのセキュリティチェックを実行してください
```

### Step 2: 基本情報の確認【必須】

Agentがプロジェクトを自動分析し、基本情報を収集します。以下のような確認が表示されます：

```
📋 基本情報の確認をお願いします

| 項目 | 値 |
|------|-----|
| プロジェクト名 | MyWebApp |
| アプリ種別 | web |
| 公開範囲 | public |
| 顧客情報取扱 | true |
| 技術スタック | Python, FastAPI, PostgreSQL |

修正が必要な項目があればお知らせください。
問題なければ「確認OK」とお伝えください。
```

- 問題なければ → **「確認OK」** と返答
- 修正が必要な場合 → 修正内容を伝える

> **重要**: この確認が完了するまで、チェックは開始されません。

### Step 3: チェック完了 → レポート確認

チェック完了後、作業ディレクトリに結果が出力されます。

| チェック種別 | 統合レポート | HTMLレポート |
|-------------|-------------|-------------|
| WebAP | `webapp-security-check/results/consolidated-report.md` | `webapp-security-check/results/webapp-report.html` |
| System | `system-security-check/results/consolidated-report.md` | `system-security-check/results/system-report.html` |

### 特定の章のみチェック

SubAgentを直接呼び出して、特定領域のみチェックすることも可能です：

> ドロップダウンから **`webapp-input-validation`** を選択し、以下のメッセージを送信

```
入力検証のセキュリティチェックを実行してください
```

> ドロップダウンから **`webapp-authentication`** を選択し、以下のメッセージを送信

```
認証・認可のセキュリティチェックを実行してください
```

---

## 実行フロー

```mermaid
graph TD
    D[対象プロジェクト] --> E[Orchestrator Agent]
    T["security-checklist-templates/"] --> E
    E --> F["Step 1: 作業ディレクトリ作成"]
    F --> G["Step 2: プロジェクト構成分析"]
    G --> H["Step 3: 基本情報収集"]
    H --> I{"ユーザー確認"}
    I -->|"確認OK"| J["Step 4: チェック計画書作成"]
    J --> K["Step 5: テンプレートファイルコピー"]
    K --> L["Step 6: 分散チェック実行"]
    L -->|runSubagent| M["SubAgent 1"]
    L -->|runSubagent| N["SubAgent 2"]
    L -->|runSubagent| O["SubAgent N..."]
    M --> P["Step 7: 結果統合"]
    N --> P
    O --> P
    P --> Q["統合レポート生成"]
    Q --> R["Step 8: HTMLレポート生成"]
```

### 処理の概要

1. **作業ディレクトリ作成** — `{type}-security-check/` を自動作成
2. **プロジェクト構成分析** — 技術スタック・ディレクトリ構成を自動検出
3. **基本情報収集 + ユーザー確認** — プロジェクト情報を収集 → ユーザー確認（必須）
4. **チェック計画書作成** — 実行するチェックの計画を策定
5. **テンプレートコピー** — `security-checklist-templates/` → `results/` にコピー
6. **分散チェック実行** — 各SubAgentがテンプレートの「（未記入）」部分にチェック結果を記入
7. **結果統合・レポート生成** — 全SubAgentの結果を集約し `consolidated-report.md` を生成
8. **HTMLレポート生成** — 結果フォルダからブラウザで閲覧可能な自己完結型HTMLレポートを生成

---

## 成果物

```mermaid
flowchart LR
    subgraph Output["{type}-security-check/"]
        A["project-structure.md<br/>プロジェクト構成分析"]
        B["basic-info.md<br/>基本情報"]
        C["check-plan.md<br/>チェック計画書"]
        subgraph Results["results/"]
            D["01-*.md ～ 07/08-*.md<br/>各章チェック結果"]
            E["consolidated-report.md<br/>統合レポート"]
            F["{type}-report.html<br/>HTMLレポート"]
        end
    end
```

| ファイル | 説明 |
|----------|------|
| `project-structure.md` | プロジェクト構成分析結果 |
| `basic-info.md` | 基本情報（ユーザー確認済み） |
| `check-plan.md` | チェック実行計画書 |
| `results/01-*.md` ～ `results/07or08-*.md` | 各章のチェック結果 |
| **`results/consolidated-report.md`** | **統合レポート（Markdown）** |
| **`results/{type}-report.html`** | **HTMLレポート（ブラウザ閲覧・CSV出力対応）** |

### 判定区分

> [!IMPORTANT]
> 以下の判定はAIによる一次スクリーニング結果です。各項目の判定を担当者が確認し、必要に応じて判定を修正してください。

| 判定 | 説明 |
|------|------|
| ✅ 実装済み | セキュリティ対策が適切に実装されている |
| ⚠️ 一部対応 | 対策はあるが改善の余地がある |
| ❌ 未実装 | セキュリティ対策が実装されていない |
| ➖ 対象外 | 技術スタック/アーキテクチャ上、該当しない |

### 最終レポートのサンプル

```markdown
# セキュリティチェック最終レポート

## サマリー

| 判定 | 件数 |
|------|------|
| ✅ 実装済み | 98件 |
| ⚠️ 一部対応 | 12件 |
| ❌ 未実装 | 3件 |
| ➖ 対象外 | 11件 |

## 優先対応事項

### 🔴 緊急（❌ 未実装）
| 項目ID | 項目名 | ファイル | 推奨対策 |
|--------|--------|----------|----------|
| [1-5] | CSRFトークン検証 | src/app.ts | CSRFトークンの実装 |

### 🟡 要改善（⚠️ 一部対応）
| 項目ID | 項目名 | ファイル | 現状 | 推奨対策 |
|--------|--------|----------|------|----------|
| [2-3] | パスワードポリシー | src/auth.ts | 8文字以上 | 12文字以上推奨 |
```

---

## HTMLビューワ・レポート

チェック結果をブラウザ上でインタラクティブに確認できるHTMLビューワを提供しています。チェック完了後に自動生成されるHTMLレポート、またはビューワテンプレートを直接利用できます。

### 機能

| 機能 | 説明 |
|------|------|
| **ブラウザ閲覧** | HTMLファイルをダブルクリックするだけで動作（外部依存ゼロ・オフライン対応） |
| **KPIダッシュボード** | 実装済・部分実装・未対応・N/A・未確認の件数と割合を一目で把握 |
| **章別・カテゴリ別一覧** | 全項目をテーブル形式で表示、行クリックで詳細（チェック結果・要件全文）を展開 |
| **検索・フィルタ** | 要件・カテゴリ・判定・レベルでの絞り込み検索 |
| **CSV出力** | 全項目をCSV形式でエクスポート（Excel等で二次利用・管理台帳への転記に便利） |
| **フォルダ読込** | チェック結果フォルダを選択するだけでレポートを自動構築 |

### 利用方法

#### 方法 1: 自動生成されたHTMLレポートを開く（推奨）

チェック完了後、`results/` 内に生成された `{type}-report.html` をブラウザで開きます。このファイルにはチェック結果が埋め込まれており、そのまま閲覧可能です。

```
# 生成されるHTMLレポート
webapp-security-check/results/webapp-report.html
system-security-check/results/system-report.html
```

#### 方法 2: ビューワテンプレートからフォルダを読み込む

1. HTMLビューワテンプレートをブラウザで開く
   - WebAP: `.github/security-checklist-templates/html-viewer/webapp-viewer-template.html`
   - System: `.github/security-checklist-templates/html-viewer/system-viewer-template.html`
2. 画面上部の「📂 フォルダを読み込む」ボタンをクリック
3. チェック結果フォルダ（`{type}-security-check/`）を選択
4. `basic-info.md` と `results/*.md` が自動検出され、レポートが表示される

### 画面構成

| タブ | 内容 |
|------|------|
| **サマリ** | 章別の判定結果カード + 静的解析の限界事項 |
| **📋 基本情報** | `basic-info.md` の内容をMarkdownレンダリング表示 |
| **章別一覧** | 全項目テーブル（検索・フィルタ・行クリック展開対応） |
| **優先度** | 高優先度（❌ 必須 未対応）・中優先度（⚠️ 部分実装）の一覧 |

> **Note**: CSVエクスポートは「章別一覧」タブの「📄 CSV出力」ボタンから実行できます。出力されたCSVはExcelで開いて管理台帳への転記やフィルタリングに活用できます。

---

## SubAgent一覧

### WebAPセキュリティチェック（7 SubAgents）

| SubAgent | 担当領域 | チェック内容 |
|----------|---------|-------------|
| `webapp-input-validation` | 入力検証 | SQLi, XSS, パストラバーサル, コマンドインジェクション, オープンリダイレクト, マスアサインメント, APIレスポンスエスケープ |
| `webapp-authentication` | 認証認可 | 認証, パスワード, 認可, MFA, サーバ証明書, IDOR対策 |
| `webapp-session` | セッション | セッション固定, タイムアウト, Cookie, 無効化, CSRF, Web Storage, Cookie機密情報, ログインCSRF |
| `webapp-communication` | 通信 | HTTPS, 証明書, CORS, APIセキュリティ, レスポンスキャッシュ制御 |
| `webapp-data-protection` | データ保護 | 暗号化, ログ, 個人情報, 一時ファイル, Cookie/JWTペイロード機密データ検出 |
| `webapp-error-handling` | エラー処理 | エラー非表示, ハンドラ, ログ, デバッグ |
| `webapp-dependencies` | 依存関係 | 脆弱性, ロックファイル, 非推奨, ライセンス |

### システムセキュリティチェック（8 SubAgents）

| SubAgent | 担当領域 | チェック内容 |
|----------|---------|-------------|
| `system-governance` | ガバナンス | 組織体制, 外部委託, 第三者サービス |
| `system-physical-security` | 物理セキュリティ | サーバ設置エリアの入退管理, 施錠管理 |
| `system-client-device` | クライアント端末 | 端末設置エリア, クライアント端末セキュリティ |
| `system-server` | サーバ | サーバセキュリティ設定 |
| `system-network` | ネットワーク | NWセキュリティ設定 |
| `system-system-common` | システム共通 | 共通セキュリティ設定 |
| `system-data-protection` | データ保護 | システム内情報保護, 暗号化 |
| `system-availability` | 可用性・運用 | 可用性, インシデント対応, 運用保守, 廃止 |

---

## ディレクトリ構成

```
.github/
├── agents/                              # Agent定義ファイル
│   ├── webapp-security-check.agent.md       # WebAPオーケストレーター
│   ├── system-security-check.agent.md       # Systemオーケストレーター
│   ├── webapp-*.agent.md                    # WebAP SubAgents (7個)
│   └── system-*.agent.md                    # System SubAgents (8個)
└── security-checklist-templates/        # チェック項目テンプレート
    ├── webapp/                          # WebAP用 (7ファイル, 124項目)
    ├── system/                          # System用 (8ファイル, 220項目)
    └── html-viewer/                     # HTMLビューワテンプレート
        ├── webapp-viewer-template.html      # WebAP用
        ├── system-viewer-template.html      # System用
        └── generate-report.sh               # HTML自己完結レポート生成
```

### チェック結果出力先（実行時に自動生成）

```
webapp-security-check/    # WebAPチェック結果
system-security-check/    # Systemチェック結果
```

---

## FAQ・トラブルシューティング

### SubAgent呼び出しが失敗する

VS Code設定で `chat.customAgentInSubagent.enabled` が `true` になっているか確認してください。

### チェック結果の項目数がチェックリストより少ない

1. `results/` ディレクトリにテンプレートファイルが正しくコピーされているか確認
2. 各テンプレートに `[番号]` 形式で全項目が記載されているか確認
3. SubAgentが途中でエラー終了していないか確認

### 特定の技術スタックのチェックが正しく動作しない

プロジェクト分析時に技術スタックを自動検出します。検出が正しくない場合は、基本情報確認時に修正を伝えてください。

### 「確認OK」を返さないとどうなる？

チェックは開始されません。基本情報の確認はセキュリティチェックの精度を担保するために必須のステップです。

### チェック精度を高めるために

| 推奨事項 | 理由 |
|---------|------|
| プロジェクト全体をVS Codeで開く | 分析対象が適切に認識される |
| `package.json` / `requirements.txt` を最新化 | 依存関係チェックの精度向上 |
| 設定ファイルをルートに配置 | 技術スタック検出の精度向上 |
| ソースコードにコメントを記載 | セキュリティ対策の意図が伝わりやすい |

### 既知の制限事項

- **トークン制限**: 大規模プロジェクトではSubAgent内でトークン制限に達する場合があります。対象ディレクトリを絞ってください
- **バイナリファイル**: コンパイル済みコードは分析対象外
- **動的コード生成**: 実行時に生成されるコードは静的解析不可

### 静的解析の限界

本ツールはソースコード静的解析に基づくため、以下の領域は検出が困難です。最終レポートにはこの制約が明記されます。

| カテゴリ | 静的解析で検出困難な事項 | 推奨される追加テスト |
|---------|------------------------|---------------------|
| エラー処理 | 特殊パラメータ投入（`'`、nullバイト等）時のスタックトレース表示 | ファジングテスト、ペネトレーションテスト |
| セッション管理 | 外部IdP（Okta、Auth0等）連携時のログアウト後トークン無効化 | ランタイム検証、IdP統合テスト |
| HTTPヘッダ | リバースプロキシ（Nginx/CloudFront等）によるヘッダ上書き後の実際のレスポンスヘッダ | `curl -I` による実レスポンス確認 |
| 認可制御 | リソースIDベースのアクセス制御の実行時動作（IDOR） | APIエンドポイントに対する手動テスト |

---

## 関連リンク

- [AI-DLC Skills ガイド](../ai-dlc-skills/README.md)
- [Copilot Prompts ガイド](../copilot-prompts/README.md)
- [GitHub Projects連携 ガイド](../github-projects/README.md)
