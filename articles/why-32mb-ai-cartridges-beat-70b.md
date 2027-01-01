---
title: "なぜ70Bモデルではなく「9B常駐＋32MB LoRAカートリッジ5ms切替」を作ったのか"
emoji: "🕹️"
type: "tech"
topics: ["llm", "lora", "applesilicon", "localllm", "ai"]
published: true
---

## はじめに：ローカルAIの「モデル入れ替え待ち」をなくしたい

16GB〜24GB RAMのApple Silicon MacでローカルLLMを実務に使おうとすると、必ず壁にぶつかります。

- コーディング用モデルから、財務分析や医療・セキュリティ用のモデルへ切り替えるたびに **数GB〜数十GBの重みをRAMから退避・再ロードする待ち時間（5〜30秒）** が発生する
- 70Bクラスの汎用モデルを実用的な4bit（Q4）量子化で動かそうとすると **約40GB以上のメモリ（コンテキスト長次第でさらに増加）** が目安になり、一般的な16GB MacBookではそもそも動かない
- かといって汎用9Bモデル単体では、専門領域の多段階計算（DCF、薬物動態、プロトコル数値計算）で平然とハルシネーションを起こす

この問題を解決するために、1989年のゲームボーイと同じ **「本体（コンソール）とソフト（カートリッジ）の分離」** をLLMアーキテクチャに持ち込んだのが **NEUROBOY 9B** です。

:::message
**この記事のポイント**
- **Qwen3.5-9Bベースコア（約6GB RAM）** をApple Silicon Metalに1つだけ常駐
- 各専門分野は **約32MB（INT4量子化 `.nbcart`）のLoRAカートリッジ** として分離し、ベース常駐・アダプターRAM読み込み済み環境で **5ms未満** でホットスワップ
- 暗記に頼らず **一次データMCPツール ＋ サンドボックスPython（`Decimal`）** で検算する設計
- 登録不要・無料で今すぐ試せる: https://neuroboy.ai/?utm_source=zenn&utm_campaign=cartridge_arch
:::

---

## カートリッジ・アーキテクチャの全体像

NEUROBOYは「巨大な1モデルにすべてを暗記させる」のではなく、**言語・推論構造は9Bコア、専門の思考手順とツール呼び出し習慣は32MBカートリッジ、事実と算数は一次データAPIとPythonサンドボックス** という3層に責務を分離しています。

```mermaid
flowchart LR
    U["ユーザー / Claude Code / MCPクライアント"] --> C["常駐ベースコア<br/>Qwen3.5-9B 約6GB RAM<br/>3:1 Gated-DeltaNet + Attention"]
    subgraph Cartridges ["32MB INT4 LoRAカートリッジ / 5ms未満で切替"]
        F["FIN-01 米国株・SEC"]
        D["DEV-02 Rust・セキュリティ"]
        M["MED-03 臨床・PK"]
        X["XRP-07 XRPLプロトコル"]
        H["HIP3-06 Hyperliquid"]
    end
    C <--> Cartridges
    C --> MCP["読み取り専用MCP<br/>SEC EDGAR / OSV.dev / XRPL / HL"]
    C --> PY["Python Decimal サンドボックス<br/>検算・シミュレーション"]
```

### なぜ 5ms 未満で専門を切り替えられるのか

ベースとなる **Qwen3.5-9B**（3:1 Gated-DeltaNet＋Full Attentionハイブリッド構成）の重みは、16GB Apple Silicon Macのユニファイドメモリ（約6GB）またはクラウド上のL40S GPU（FP8）に **固定（Frozen）で常駐** させたままにします。

各専門カートリッジは、中層〜後層の専門タスク寄与レイヤー（[Circuit Atlas](https://neuroboy.ai/atlas) で可視化）に適用される **約32MB（v4.4マニフェストで32.4MB）のINT4アダプター** です。

ベースモデルの再ロードが一切発生しないため、ベース重みが常駐しアダプターがすでにRAM上にある状態（Warm RAM）でのカートリッジ切り替え（例：`FIN-01` → `DEV-02` → `XRP-07`）は **5ms未満** で完了します（※初回ディスク読み込み時はストレージI/Oが別途発生します）。

| 項目 | NEUROBOY 9B（カートリッジ方式） | 従来のローカルLLM運用（モデル切替） |
| :--- | :--- | :--- |
| **専門切替レイテンシ** | **5ms未満**（Warm RAMスワップ） | 5〜30秒（数GB〜数十GBを再ロード） |
| **ベース必要メモリ** | **約6GB RAM**（16GB Macで余裕） | 70B Q4量子化で約40GB+ RAM目安 |
| **専門追加コスト** | 約32MBの `.nbcart` ファイルを追加 | 数GB単位のモデルを丸ごと追加 |
| **数値・事実の検証** | 一次データMCP ＋ Python `Decimal` 実行 | モデルの学習時記憶に依存 |

---

## 「流暢さ」だけでは専門実務で事故る理由

汎用LLMに米国株のDCFやバンコマイシン投与量、M&Aウォーターフォールを計算させると、最も厄介な失敗が起きます。**落ち着いた自然な日本語・英語のまま、存在しないフリーキャッシュフローを捏造し、計算を間違える** のです。トーンが変わらないため、人間が見抜きにくいのが致命的です。

> 答えを検証できないなら、モデルを大きくしても「より説得力のある間違い」が増えるだけです。

ニューラルネットワークは「データベース」としても「電卓」としても不向きです。NEUROBOYのカートリッジは、**いつどのツールを呼び出し、どの数式をPythonで検算すべきか** という専門家のワークフロー習慣に特化して学習しています。

1. **一次データソースから直接取得（28の無料読み取り専用MCPツール）**
   - 米国株: SEC EDGAR XBRL（10-K / 10-Q）
   - Rustセキュリティ: Google OSV.dev / RustSec / crates.io
   - XRPL: メインネット XLS-30 AMMプール・CLOBオーダーブック
   - Hyperliquid: Mark価格・1時間Funding・L2板
   - 医療: OpenFDA・PubMed・ClinicalTrials.gov
2. **多段階計算はPython `Decimal` サンドボックスで実行**
   - 浮動小数点誤差や暗算ミスを防ぎ、実行されたコードをそのまま確認・再実行可能

---

## 内部評価ベンチマーク（Base 9B vs 専門LoRA）

凍結したQwen3.5-9Bベースモデル単体と、v4.5専門LoRAアダプター適用後のスコアを比較した結果です（同一のPythonサンドボックス実行環境・同一評価プロンプト・Greedy decoding `do_sample=False`）。

:::message alert
**評価条件の注記（透明性のため明記）**
以下は社内の小規模な専門計算テストスイートによる計測値であり、v4.4配布形式（約32.4MB INT4 `.nbcart`）へ量子化エクスポートする前の **v4.5 BF16 LoRAアダプター** での測定結果です（Base 9Bは各領域30問、v4.5専門LoRAは拡張40問スイートで計測しているため分母が異なります。最新のv4.6評価結果は https://neuroboy.ai/benchmarks をご覧ください）。INT4量子化後の精度は別途検証中であり、BF16と同一であることを保証するものではありません。また、本記事およびNEUROBOYは研究開発・教育目的であり、**医療上の判断・投薬量決定・投資・法的助言には使用しないでください**。
:::

| カートリッジ | 専門領域 | Base 9B | 専門LoRA (BF16) | 改善幅 |
| :--- | :--- | ---: | ---: | ---: |
| **FIN-01** | Wall St. Quant（米国株・SEC） | 10.0% | **100.0%** | +90.0 pts |
| **DEV-02** | Systems Dev（Rust・CVE監査） | 13.3% | **100.0%** | +86.7 pts |
| **MED-03** | Clinical MD（薬物動態・臨床参考） | 3.3% | **97.5%** | +94.2 pts |
| **PWR-04** | Grid Ops（電力系統・RoCoF） | 3.3% | **100.0%** | +96.7 pts |
| **LAW-05** | M&A Counsel（買収契約・Waterfall） | 3.3% | **100.0%** | +96.7 pts |
| **HIP3-06** | Hyperliquid Quant（無期限先物） | 3.3% | **100.0%** | +96.7 pts |
| **XRP-07** | XRPL Protocol（XLS-30 AMM・CLOB） | 6.7% | **90.0%** | +83.3 pts |

### 向いていない用途（正直な線引き）

小説の執筆、20分野を横断するオープンエンドなブレスト、15万トークンの巨大コードベースの一括要約には、ClaudeやGPTなどのフロンティア・クラウドモデルを使うべきです。

NEUROBOYが狙っているのは **「狭く、再現性と検算が求められ、できればクラウドに機密データを投げたくない専門ワークフロー」** です。

---

## 16GB Macでのローカル実行 & MCP連携

### 1. macOS（Apple Silicon）ローカルアプリ（署名・Apple公証済）

```bash
brew install --cask neuroboy-ai/neuroboy/neuroboy
```

アプリを起動するとローカルOpenAI互換API（`http://127.0.0.1:8091/v1`）も立ち上がるため、オフライン環境でもNEUROBOYデスクトップアプリ本体や、localhostへ直接接続できるクライアント（**Continue / Zed / OpenAI Python SDK / `curl`** 等）からローカル9Bカートリッジを推論できます。各カートリッジはSHA-256チェックサムでバージョン固定可能です。

（※ローカル9B推論自体は端末内で完結しますが、ライブMCPツール利用・初回ライセンス確認・任意のFrontier Bridge連携時は外部通信が発生します。また、Cursorのようにカスタムエンドポイント経由でも自社サーバーを経由するIDEでは完全オフライン利用はできません。）

### 2. Claude Code / Cursor から無料MCPサーバーだけ使う

モデル自体はClaudeやCursorを使いつつ、NEUROBOYの28個の読み取り専用MCPツールだけを **APIキー不要・無料** で接続することもできます。

```bash
claude mcp add --transport http neuroboy https://neuroboy.ai/mcp
```

### 3. ブラウザで今すぐ試す（登録不要・無料）

- コンソール体験（3カートリッジ無料）: https://neuroboy.ai/?utm_source=zenn&utm_campaign=cartridge_arch
- 16GB Macオフラインガイド（日本語）: https://neuroboy.ai/ja/local-ai
- 詳細ベンチマーク: https://neuroboy.ai/benchmarks
- Circuit Atlas（レイヤー可視化）: https://neuroboy.ai/atlas

---

## 関連記事（NEUROBOY 技術シリーズ）

- [Qwen3.5-9B + 32MB LoRAを5msで切り替えるローカルAIとClaude Code向け無料MCPサーバーを作った](https://zenn.dev/neuroboy/articles/neuroboy-9b-lora-cartridge-mcp)
- [Cargo.tomlだけでは見落とす推移的脆弱性：Cargo.lock × OSV.dev × MCPでRust CVEを即時監査する](https://zenn.dev/neuroboy/articles/rust-cargo-lock-cve-osv-mcp)
- [XRPLのXLS-30 AMMとネイティブCLOBの統合ルーティング・24時間オークション枠の仕組みとMCPリアルタイム分析](https://zenn.dev/neuroboy/articles/xrpl-xls30-amm-clob-auction-mcp)
- [LLMの数値捏造を防ぐ米国株DCFパイプライン：SEC EDGAR XBRL × 5×5 WACC感応度グリッドをMCPで自動化する](https://zenn.dev/neuroboy/articles/sec-edgar-xbrl-dcf-sensitivity-mcp)
- [Hyperliquidの隔離マージン清算価格と1時間ごとのFunding DriftをPythonとMCPでリアルタイム計算する](https://zenn.dev/neuroboy/articles/hyperliquid-liquidation-funding-drift-mcp)
