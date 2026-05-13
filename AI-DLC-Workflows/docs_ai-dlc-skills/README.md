# 🤖 AI-DLC Skills ガイド

AI-DLC（AI-Driven Development Life Cycle）Skills は、AIがソフトウェア開発プロセス全体を適応的にガイドするワークフローを **GitHub Copilot Skills** として実装したものです。

---

## 📋 目次

- [概要](#概要)
- [公式AI-DLCとの関係](#公式ai-dlcとの関係)
- [セットアップ](#セットアップ)
- [使い方](#使い方)
- [スキル一覧](#スキル一覧)
- [エージェント](#エージェント)
- [プロンプト](#プロンプト)
- [ワークフロー図](#ワークフロー図)
- [ディレクトリ構成](#ディレクトリ構成)

---

## 概要

### 🎯 AI-DLC Skills で実現できること

- **INCEPTION Phase（計画・アーキテクチャ）**: 要件分析、UIモックアップ、ユーザーストーリー作成、アプリケーション設計
- **CONSTRUCTION Phase（設計・実装）**: 機能設計、NFR設計、インフラ設計、コード生成、セキュリティチェック、テスト
- **OPERATIONS Phase（運用）**: デプロイメント、監視（将来拡張予定）

### 🔑 主な特徴

- **適応的実行**: プロジェクトの状況に応じて必要なステージのみ実行
- **プログレッシブローディング**: 必要なスキルをオンデマンドで読み込み
- **上流ドキュメントフィードバック**: 各ステージ承認後に前段階ドキュメントを自動更新し最新化
- **Single Source of Truth**: 各情報は1つのドキュメントにのみ存在。重複は削除し参照リンクで代替
- **完全な監査証跡**: すべてのやり取りを `audit.md` に記録。ドキュメント変更履歴はGitで追跡
- **日本語対応**: ドキュメントと回答は日本語で作成

---

## 公式AI-DLCとの関係

### 公式リポジトリ

🔗 **[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)**

公式のAI-DLC workflowsは、**Amazon Kiro** や **Amazon Q Developer** 向けに設計されています。

### 本テンプレートの位置づけ

| 項目 | 公式 AI-DLC | 本テンプレート |
|------|-------------|----------------|
| **対象ツール** | Kiro, Amazon Q Developer | GitHub Copilot, VS Code, 汎用AIツール |
| **フォーマット** | Kiro専用フォーマット | GitHub Skills + Instructions |
| **利用範囲** | AWS エコシステム | 汎用（ツール非依存） |
| **カスタマイズ** | 限定的 | 柔軟に拡張可能 |

### 技術的な変換内容

#### 1. Skills化（`.github/skills/`）

公式のワークフローステージを **GitHub Copilot Skills** として再構成。各スキルには以下が含まれます：
- `SKILL.md`: スキルの概要と実行ルール
- `references/`: 詳細な参照ドキュメント

#### 2. Instructions化（`.github/copilot-instructions.md`）

GitHub Copilotの `copilot-instructions.md` として、ワークフロー全体の制御ロジックを記述：
- スキルの読み込み順序
- フェーズ間の遷移ルール
- ユーザー承認フロー
- 監査証跡の記録ルール

---

## セットアップ

### 前提条件

- **GitHub Copilot** が有効なアカウント
- **VS Code** + GitHub Copilot拡張機能

### 1. テンプレートの導入

1. GitHubでテンプレートリポジトリを開く
   👉 https://github.com/nttdocomo-com/aidlc-project-template

2. **Code** → **Download ZIP** でダウンロード

3. ZIPを展開し、`.github/` ディレクトリを自分のプロジェクトのルートにコピー

> **Note**: `.github/` を配置するだけで AI-DLC Skills が利用可能になります。
> `docs/` や `scripts/` は必要に応じてコピーしてください。

### 2. GitHub Copilot の設定確認

VS Codeで以下を確認：

1. GitHub Copilot拡張機能がインストールされている
2. GitHub Copilot Chatが有効
3. `.github/copilot-instructions.md` が認識されている

### 3. Copilot Agent機能の有効化

#### VS Code での設定

1. **設定を開く**（`Cmd+,` / `Ctrl+,`）

2. **Agent機能を有効化**
   - 検索バーに `github.copilot.chat.agent` と入力
   - 以下の設定を有効化：
     - `Github › Copilot › Chat: Agent` → ✅ 有効
     - `Github › Copilot › Chat › Agent: Enable` → ✅ 有効

3. **settings.json で直接設定する場合**
   ```json
   {
     "github.copilot.chat.agent.enabled": true,
     "chat.agent.enabled": true
   }
   ```

#### 有効化の確認

Copilot Chatで `@` を入力し、エージェント一覧が表示されることを確認：
- `@workspace` - ワークスペース全体を参照
- `@terminal` - ターミナル操作
- `@vscode` - VS Code設定

> **Note**: Agent機能により、AIがファイル作成・編集、ターミナル実行などの操作を自律的に行えるようになります。AI-DLCのワークフロー実行に必須の機能です。

### 4. AI-DLCワークフローの開始

GitHub Copilot Chatで以下のように入力：

```
新しいプロジェクトを開始したい
```

または

```
AI-DLCワークフローを開始
```

AIが自動的に `aidlc-core` スキルを読み込み、ワークフローを開始します。

---

## 使い方

### 新規プロジェクトの開始

1. **Copilot Chat を開く**（`Cmd+Shift+I` / `Ctrl+Shift+I`）

2. **開発リクエストを入力**
   ```
   ユーザー管理機能を持つWebアプリケーションを作成したい
   ```

3. **AIがワークフローをガイド**
   - Workspace Detection → 新規/既存プロジェクト判定
   - UI Mockup → 画面プロトタイプ生成（Web UIの場合）
   - Requirements Analysis → 要件の明確化
   - User Stories → ストーリー作成
   - ... 各フェーズを順次実行

4. **成果物の確認**
   - `aidlc-docs/` ディレクトリに成果物が生成
   - `aidlc-state.md` で進捗を確認
   - `audit.md` で全やり取りを確認

### セッションの再開

中断したプロジェクトを再開する場合：

```
前回の続きから再開したい
```

AIが `aidlc-state.md` を読み込み、適切なステージから再開します。

---

## スキル一覧

### INCEPTION Phase（計画）

| スキル | 説明 | 実行条件 |
|--------|------|----------|
| `aidlc-core` | コアワークフロー管理 | 常時 |
| `aidlc-session` | セッション継続管理 | 再開時 |
| `aidlc-workspace-detection` | ワークスペース分析 | 常時 |
| `aidlc-reverse-engineering` | 既存コード分析 | Brownfieldのみ |
| `aidlc-ui-mockup` | UIモックアップ生成 | Web UIアプリのみ |
| `aidlc-requirements` | 要件分析 | 常時 |
| `aidlc-user-stories` | ユーザーストーリー生成 | 条件付き |
| `aidlc-workflow-planning` | 実行計画作成 | 常時 |
| `aidlc-application-design` | アプリケーション設計 | 条件付き |
| `aidlc-units-generation` | 作業単位分解 | 条件付き |
| `aidlc-development-standards` | 開発標準定義 | 複数ユニット時 |

### CONSTRUCTION Phase（実装）

| スキル | 説明 | 実行条件 |
|--------|------|----------|
| `aidlc-functional-design` | 機能設計 | 条件付き |
| `aidlc-nfr` | 非機能要件設計 | 条件付き |
| `aidlc-infrastructure-design` | インフラ設計 | 条件付き |
| `aidlc-code-generation` | コード生成 | 常時 |
| `aidlc-security-check` | セキュリティチェック | 推奨 |
| `aidlc-build-test` | ビルド・テスト | 常時 |

### OPERATIONS Phase（運用）

| スキル | 説明 | 実行条件 |
|--------|------|----------|
| `aidlc-operations` | 運用管理 | 将来実装予定 |

### Document Generation（ドキュメント生成）

| スキル | 説明 | 実行条件 |
|--------|------|----------|
| `screen-transition-doc` | 画面遷移図・機能一覧・URL一覧・API紐付けドキュメント生成 | ユーザーリクエスト時 |
| `webapi-spec` | WebAPI仕様書生成（セキュリティ診断観点含む） | ユーザーリクエスト時 |

> 📝 これらのスキルはAI-DLCワークフローとは独立して単体でも利用可能です。脆弱性診断の提出資料としても活用できます。
> 詳細は [ドキュメント生成ツール ガイド](../document-generation/README.md) を参照してください。

### Utility Skills（ユーティリティ）

| スキル | 説明 | 実行条件 |
|--------|------|----------|
| `websearch` | Web検索（DuckDuckGo HTML版 + fetch_webpage）で最新情報を取得し回答を生成 | 最新情報が必要な場合・ユーザーリクエスト時 |

> 📝 `websearch` スキルは [nttdocomo-com/ai-driven-development-sample](https://github.com/nttdocomo-com/ai-driven-development-sample) のwebsearchに関するプロンプト・スキルをベースに作成されています。

---

## エージェント

`.github/agents/` ディレクトリには、役割特化型のAIエージェントが定義されています：

| エージェント | 説明 |
|-------------|------|
| `developer.agent.md` | フルスタック開発エージェント（Python, TypeScript, CloudFormation） |
| `infrastructure.agent.md` | インフラストラクチャ専門エージェント |
| `test-specialist.agent.md` | テスト専門エージェント |

### エージェントの使用方法

Copilot Chatで `@workspace` を使用してエージェントを呼び出します：

```
@workspace /developer このAPIエンドポイントを実装して
```

---

## プロンプト

`.github/prompts/` ディレクトリには、再利用可能なプロンプトテンプレートがあります：

| プロンプト | 説明 |
|-----------|------|
| `create-issue.prompt.md` | AIDLC成果物からGitHub Issue作成 |
| `code-review.prompt.md` | コードレビュー支援 |
| `restart.prompt.md` | ワークフロー再開 |
| `history.prompt.md` | 履歴確認 |

詳細は [Copilot Prompts ガイド](../copilot-prompts/README.md) を参照してください。

---

## ワークフロー図

```mermaid
flowchart TD
    Start(["User Request"])
    
    subgraph INCEPTION["🔵 INCEPTION PHASE"]
        WD["Workspace Detection"]
        RE["Reverse Engineering<br/>(⚠️ Brownfieldのみ)"]
        UM["UI Mockup<br/>(⚠️ Web UIのみ)"]
        RA["Requirements Analysis"]
        Stories["User Stories"]
        WP["Workflow Planning"]
        AppDesign["Application Design"]
        UnitsG["Units Generation"]
        DS["Development Standards"]
    end
    
    subgraph CONSTRUCTION["🟢 CONSTRUCTION PHASE"]
        FD["Functional Design"]
        NFR["NFR Requirements<br/>& Design"]
        ID["Infrastructure Design"]
        CG["Code Generation"]
        SC["Security Check"]
        BT["Build and Test"]
    end
    
    Start --> WD
    WD -.-> RE
    WD -.-> UM
    WD --> RA
    RE -.-> UM
    UM --> RA
    RA -.-> Stories
    RA --> WP
    Stories --> WP
    WP -.-> AppDesign
    AppDesign -.-> UnitsG
    UnitsG -.-> DS
    DS --> FD
    FD -.-> NFR
    NFR -.-> ID
    ID --> CG
    CG --> SC
    SC --> BT
    BT --> End(["Complete"])
```

> **───** は必須ステージ、**- - -** は条件付きステージを示します。
> 各ステージのユーザー承認後、上流ドキュメントフィードバック更新が実行されます。

---

## ドキュメント管理方針

### 上流ドキュメントフィードバック更新

各ステージのユーザー承認後、前段階（上流）のドキュメントを最新の知見で自動更新します。

| ルール | 内容 |
|------|------|
| **上書き更新** | 古い記述は最新内容に置換。変更履歴はGitで追跡 |
| **重複排除** | 同一情報の重複を削除し、参照リンクに置換 |
| **Planファイル除外** | `*-plan.md` はチェックボックス管理用のため更新対象外 |
| **フォルダ指定** | 更新対象はフォルダ単位で指定し、ファイル構成変更に柔軟対応 |

詳細は各スキルの `references/upstream-document-update.md` を参照してください。

---

## ディレクトリ構成

### AI-DLC Skills 関連ファイル

```
.github/
├── copilot-instructions.md       # ワークフロー制御ロジック
├── skills/                        # AI-DLCスキル定義（20スキル）
│   ├── aidlc-core/
│   ├── aidlc-workspace-detection/
│   ├── aidlc-ui-mockup/
│   ├── aidlc-requirements/
│   ├── aidlc-development-standards/
│   ├── aidlc-code-generation/
│   ├── aidlc-security-check/
│   ├── screen-transition-doc/         # 画面遷移図ドキュメント生成
│   ├── webapi-spec/                   # WebAPI仕様書生成
│   ├── websearch/                     # Web検索スキル
│   └── ...
├── agents/                        # AIエージェント定義
│   ├── developer.agent.md
│   ├── infrastructure.agent.md
│   └── test-specialist.agent.md
└── prompts/                       # 再利用可能プロンプト
```

### ワークフロー実行時に生成される成果物

```
aidlc-docs/                        # AI-DLC成果物（実行時に生成）
├── inception/
│   ├── plans/                     # 各ステージの実行プラン（更新対象外）
│   ├── reverse-engineering/       # リバースエンジニアリング成果物（Brownfieldのみ）
│   ├── ui-mockup/                 # UIモックアップ成果物
│   ├── requirements/              # 要件分析成果物
│   ├── user-stories/              # ユーザーストーリー
│   └── application-design/        # アプリケーション設計
├── construction/
│   ├── plans/                     # 各ユニットの実行プラン（更新対象外）
│   ├── {unit-name}/               # ユニットごとの設計・コード
│   │   ├── functional-design/
│   │   ├── nfr-requirements/
│   │   ├── nfr-design/
│   │   ├── infrastructure-design/
│   │   ├── security/
│   │   └── code/
│   └── build-and-test/
├── aidlc-state.md                 # 状態追跡
└── audit.md                       # 監査証跡

mockups/                           # UIモックアップコード（Web UIの場合）
├── components/
├── pages/
└── package.json
```

> **Note**: `plans/` ディレクトリ内の `*-plan.md` ファイルはチェックボックス管理用のため、上流ドキュメントフィードバック更新の対象外です。

---

## 参照元

本テンプレートの一部スキル（`websearch`）は、以下のリポジトリのプロンプト・スキルをベースに作成されています。

- 🔗 **[nttdocomo-com/ai-driven-development-sample](https://github.com/nttdocomo-com/ai-driven-development-sample)** — AI駆動開発のサンプル・プラクティス集
