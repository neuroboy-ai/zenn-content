---
title: "Qwen3.5-9B + 32MB LoRAを5msで切り替えるローカルAIとClaude Code向け無料MCPサーバーを作った"
emoji: "🎮"
type: "tech"
topics: ["mcp", "claudecode", "cursor", "localllm", "xrpl"]
published: true
---

## 何を作ったか

複数の専門タスク（米国株財務、Rustセキュリティ監査、XRPLプロトコル解析、Hyperliquid板分析など）をローカルLLMでこなそうとすると、Ollama等で毎回数十GBのモデルを入れ替える待ち時間が発生します。

そこで、**1つの Qwen3.5-9B ベースコア（約6GB RAM）をApple Silicon Metalに常駐させ、29.6MBのINT4 LoRAカートリッジを5ms未満で差し替える**「ゲームボーイ型」AIコンソール **NEUROBOY 9B** を個人開発しました。

さらに、Claude Code・Cursor・Codex から **APIキー不要・無料・読み取り専用** で叩ける Streamable HTTP MCP サーバーも公開しています。

- 日本語MCPガイド: https://neuroboy.ai/ja/mcp-guide
- 16GB Mac オフライン版: https://neuroboy.ai/ja/local-ai
- 無料ツール（DCF企業価値評価 / XRPL AMMシミュレーター）: https://neuroboy.ai/ja/tools/dcf-sensitivity / https://neuroboy.ai/ja/tools/xrpl-amm-simulator
- ブラウザで無料体験（登録不要）: https://neuroboy.ai/?utm_source=zenn

## Claude Code から10秒で試す

```bash
claude mcp add --transport http neuroboy https://neuroboy.ai/mcp
```

Cursor（`.cursor/mcp.json`）の場合は以下を追加するだけです。

```json
{
  "mcpServers": {
    "neuroboy": {
      "url": "https://neuroboy.ai/mcp"
    }
  }
}
```

## APIキー不要で使える読み取り専用MCPツール

すべて Cloudflare Workers のエッジキャッシュ経由で返却され、ウォレット秘密鍵や書き込み権限は一切不要です。

- **米国株 / SEC EDGAR:** `sec_xbrl_financials`（10-K + 10-QからTTM FCF・純負債・希薄化株数を自動正規化）, `sec_edgar_filings`, `live_market_quote`
- **Rust / 依存関係監査:** `osv_vulnerabilities`（OSV.dev + RustSec）, `package_registry`（crates.io / PyPI / npm）, `github_repo_info`
- **XRPL メインネット:** `xrpl_amm_info`（XLS-30 AMMプール）, `xrpl_orderbook`, `xrpl_path_find`, `xrpl_validator_perf`
- **Hyperliquid:** `hyperliquid_perp_ctx`, `hyperliquid_l2_book`, `hyperliquid_funding_history`
- **医療・医薬:** `fda_drug_label`, `pubmed_literature`, `clinical_trials`

## Apple Silicon Mac ローカル版（署名・Apple公証済）

```bash
brew install --cask neuroboy-ai/neuroboy/neuroboy
```

ローカルOpenAI互換API（`http://127.0.0.1:8091/v1`）も同梱しているため、完全オフラインのまま Cursor 等から呼び出せます。

- GitHub: https://github.com/neuroboy-ai

まだ9Bベースなので汎用雑談ではフロンティアモデルに負けますが、「狭い専門ワークフロー × リアルタイム公式データツール」でどこまで実用になるか検証中です。触ってみて壊れた点や欲しいMCPツールがあればぜひフィードバックください。
