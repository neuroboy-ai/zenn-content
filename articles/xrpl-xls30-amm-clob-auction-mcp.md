---
title: "XRPLのXLS-30 AMMとネイティブCLOBの統合ルーティング・24時間オークション枠の仕組みとMCPリアルタイム分析"
emoji: "💧"
type: "tech"
topics: ["xrpl", "blockchain", "defi", "mcp", "web3"]
published: true
---

## 他のチェーンと決定的に違う：AMMと板（CLOB）がプロトコル層で統合されている

多くのブロックチェーンでは、AMM（自動マーケットメイカー）とオーダーブック（CLOB）は別々のスマートコントラクトとして流動性を奪い合っています。

一方、**XRP Ledger（XRPL）** では、古くからあるプロトコル・ネイティブの **CLOB（中央指値注文板）** と、**XLS-30 AMM** の両方がコアのペイメント／オファー実行エンジン内部に組み込まれており、**1トランザクションの中で限界品質（約定レート）が良い方から順に消費されます（CLOBとAMMが交互に約定する場合もあります）**。

```mermaid
flowchart LR
    TX["Cross-Currency Payment / OfferCreate"] --> ENG["XRPL コア<br/>ペイメント／オファー実行エンジン"]
    ENG --> CLOB["ネイティブ CLOB<br/>板の指値注文"]
    ENG --> AMM["XLS-30 AMM プール<br/>定積曲線 x * y = k"]
    CLOB -->|"品質が良い方から順に消費（交互約定あり）"| OUT["統合約定出力"]
    AMM -->|"品質が良い方から順に消費（交互約定あり）"| OUT
```

:::message
**この記事とあわせて使える無料ツール（APIキー不要）**
- 日本語 XRPL XLS-30 AMM シミュレーター（メインネット実データ対応）: https://neuroboy.ai/ja/tools/xrpl-amm-simulator?utm_source=zenn
- XRPL専門カートリッジ `XRP-07`: https://neuroboy.ai/cartridge?id=xrpl_proto
- Claude Code / Cursor向け無料XRPL MCPサーバー: `https://neuroboy.ai/mcp`
:::

---

## 定積AMMのスリッページとインパーマネントロス（IL）の数式

XLS-30プールは2資産のリザーブ $X, Y$ と、LP投票で決まる取引手数料 $f \in [0\%, 1\%]$ を持ちます（レジャー上は `0.001%` 単位の整数で保持されるため、`TradingFee: 500` は `50 bps = 0.50%` を意味します）。

入力量 $\Delta x$ をスワップしたときの出力・価格インパクト・インパーマネントロス（価格比 $k = P_{\text{new}} / P_0$）は以下の通りです。

```text
Δx_eff       = Δx * (1 - f)
Δy_out       = Y * Δx_eff / (X + Δx_eff)
Price_Impact = 1 - (Δy_out / Δx) / (Y / X)
IL(k)        = (2 * sqrt(k) / (1 + k)) - 1
```

相対価格が2倍（$k = 2$）になった場合、純粋な定積AMMのインパーマネントロスは **`-5.72%`** になります。数千ドル以上のスワップやLP提供を検討する場合、AMMリザーブだけでなく **CLOBの板の厚みと実効約定価格を同時に比較すること** が不可欠です。

---

## アービトラージ損失をLPへ還元する「24時間連続オークション枠」

一般的な定積AMMでは、外部CEXの価格が急変した瞬間にアービトラージャーが割安なレートを抜き去り、その逆選択コスト（LVR：Loss-Versus-Rebalancing）や価格乖離によるインパーマネントロスをLPが全面的に負う構造的な課題があります。

XLS-30はこの課題に対し、**取引手数料が90%割引になる24時間の連続オークション枠（72分 × 20スロット）** をプロトコル層で提供しています（※裁定取引の独占権ではなく、割引手数料で取引できる枠です）。

| 要素 | XLS-30 連続オークション枠の仕様 |
| :--- | :--- |
| **枠の期間** | 24時間（72分刻みの20スロットで価格が逓減） |
| **落札者の特典** | 落札者＋最大4つの承認アカウントは **取引手数料が通常の1/10（90%割引）** |
| **入札通貨** | 当該プールの **LPトークン** で入札 |
| **LPへの還元** | **前保有者への残存期間分の返金を除いたLPトークンがバーン（焼却）** → 残存LPのプール持分比率が直接上昇 |

> アービトラージャーを締め出そうとするのではなく、「割引レーン」をLPトークンで販売し、前保有者への按分返金を除いた純入札額をバーンして全LPへ自動還元する設計です。

---

## Claude Code / Cursor から XRPL メインネットをMCPで直接分析する

NEUROBOYの無料Streamable HTTP MCPサーバーには、XRPLメインネット向けの読み取り専用ツールが最初から入っています。

- `xrpl_amm_info`: XLS-30 AMMプールのリザーブ、取引手数料、オークション枠の現在情報を取得
- `xrpl_orderbook`: ネイティブCLOBのBid/Ask板の厚みを取得
- `xrpl_path_find`: クロス通貨決済の候補パスを探索（※グローバル最適パスの数学的保証ではなく候補探索）
- `xrpl_validator_perf`: バリデータ稼働率・パフォーマンスを確認

### 1コマンドで接続（APIキー不要）

```bash
claude mcp add --transport http neuroboy https://neuroboy.ai/mcp
```

接続後、例えば以下のように聞くだけで実データに基づいた分析が走ります。

```text
xrpl_amm_info と xrpl_orderbook を使って、XRPLメインネットの XRP/RLUSD プール残高・
現在手数料・CLOB板トップを比較し、10,000 XRP売却時の推定スリッページを計算して。
```

### 日本語ブラウザツール & XRP-07 カートリッジ

- 無料・登録不要の日本語シミュレーター: https://neuroboy.ai/ja/tools/xrpl-amm-simulator?utm_source=zenn
- XRPL専門カートリッジ `XRP-07`（Qwen3.5-9B + 32MB LoRA）: https://neuroboy.ai/cartridge?id=xrpl_proto
- NEUROBOY 9B コンソール（無料体験）: https://neuroboy.ai/?utm_source=zenn&utm_campaign=xrpl_amm

※本記事およびツールは技術ドキュメント・シミュレーション目的であり、投資助言ではありません。

---

## 関連記事（NEUROBOY 技術シリーズ）

- [なぜ70Bモデルではなく「9B常駐＋32MB LoRAカートリッジ5ms切替」を作ったのか](https://zenn.dev/neuroboy/articles/why-32mb-ai-cartridges-beat-70b)
- [Qwen3.5-9B + 32MB LoRAを5msで切り替えるローカルAIとClaude Code向け無料MCPサーバーを作った](https://zenn.dev/neuroboy/articles/neuroboy-9b-lora-cartridge-mcp)
- [Cargo.tomlだけでは見落とす推移的脆弱性：Cargo.lock × OSV.dev × MCPでRust CVEを即時監査する](https://zenn.dev/neuroboy/articles/rust-cargo-lock-cve-osv-mcp)
