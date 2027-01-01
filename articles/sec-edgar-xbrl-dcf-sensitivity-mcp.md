---
title: "LLMの数値捏造を防ぐ米国株DCFパイプライン：SEC EDGAR XBRL × 5×5 WACC感応度グリッドをMCPで自動化する"
emoji: "📊"
type: "tech"
topics: ["python", "mcp", "claudecode", "finance", "xbrl"]
published: true
---

## 汎用チャットボットに米国株のDCFを作らせると何が壊れるか

NVDAやMSFTのDCF（割引キャッシュフロー）バリュエーションを汎用LLMにそのまま頼むと、ほぼ確実に以下のどれかが起きます。

- 前年のフリーキャッシュフロー（FCF）を記憶から捏造する
- 営業CFは「百万ドル単位」、設備投資（CapEx）は「千ドル単位」で混ぜて引き算してしまう
- 純負債（Net Debt）を足し引きし忘れたり、希薄化後加重平均株式数（Diluted Shares）ではなく基本株式数で割ってしまう
- 前提の脆さを隠したまま「目標株価 $142.37」と小数点2桁の単一数値を自信満々に返してくる

NEUROBOYの金融専門カートリッジ **FIN-01** と日本語DCFツールでは、**10-K/10-Qの要約テキストを信用するのをやめ、SEC EDGARの公式XBRL（company-facts API）から5つの一次項目を直接構造化取得するパイプライン** を組みました。

:::message
**今すぐライブXBRLデータで試せる無料ツール（登録不要）**
- 日本語 5×5 DCF感応度シミュレーター: https://neuroboy.ai/ja/tools/dcf-sensitivity?utm_source=zenn
- NVDA ライブSEC EDGAR XBRLモデル: https://neuroboy.ai/dcf/nvda
- Claude Code / Cursor向け無料SEC EDGAR MCP: `https://neuroboy.ai/mcp`（`sec_xbrl_financials`）
:::

---

## SEC EDGAR XBRL から取得する5つの一次データ

自動DCFが壊れる原因のほとんどは高度な金融理論ではなく「単位ミス」と「項目の取り違え」です。`sec_xbrl_financials` MCPツールでは、フロー項目は直近10-K/10-QからTTM（直近12ヶ月）換算、ストック項目は最新期末残高、株式数は希薄化後加重平均株式数をそれぞれ百万単位に正規化して返します。

1. **営業キャッシュフロー（Operating Cash Flow・TTM）**
2. **設備投資（CapEx・TTM）** → 簡易プロキシ `Base_FCF = OCF - CapEx`
3. **現金および現金同等物（Cash & Equivalents・最新期末残高）**
4. **総有利子負債（Total Debt・最新期末残高）** → `Net_Debt = Total_Debt - Cash`
5. **希薄化後加重平均株式数（Weighted Average Diluted Shares）**

:::message alert
**US GAAP OCF と FCFF の違い（重要な前提）**
US GAAPの営業キャッシュフロー（OCF）には支払利息が含まれるため、厳密な企業価値評価（WACCで割り引くFCFF）では税引後支払利息 `Interest * (1 - tax_rate)` を足し戻す必要があります。低レバレッジの大型テック企業では差が小さい一方、高レバレッジ企業では `OCF - CapEx` をそのままWACCで割り引くと企業価値を過小評価する点に注意してください。
:::

---

## なぜ「単一の目標株価」ではなく 5×5 WACC感応度グリッドが必須なのか

5年分のFCF予測を現在価値へ割り引く計算自体はシンプルですが、大型株では **企業価値（EV）の約70%がターミナルバリュー（TV）に集中** します。

```python
# 5年DCF + ゴードン成長モデルの構造（簡易FCFプロキシ例）
assert wacc > g_terminal, "WACC must exceed terminal growth rate"

fcf_list = [base_fcf * ((1 + g) ** t) for t in range(1, 6)]
tv_5     = fcf_list[-1] * (1 + g_terminal) / (wacc - g_terminal)
ev       = sum(f / ((1 + wacc) ** t) for t, f in enumerate(fcf_list, 1)) \
         + tv_5 / ((1 + wacc) ** 5)
equity   = ev - (total_debt - cash)
price    = equity / diluted_shares
```

分母が `wacc - g_terminal` であるため、**WACCがわずか50bps（0.5%）動くだけで理論株価は10%前後動くことも珍しくありません**。

> WACCの200bps幅で理論株価がどう動くかが見えないなら、それはバリュエーションではなく単なる当てずっぽうです。

だからこそ、単一の目標株価ではなく **WACC × 永久成長率の5×5ヒートマップ** で前提の感応度を可視化する必要があります。

---

## XBRLでも残る落とし穴と、編集可能UIにする理由

XBRLタグはスクレイピング要約よりはるかに正確ですが、万能ではありません。

- 企業ごとにカスタム・タクソノミタグを変更することがある
- 変則決算期（例：NVDAの1月決算）や、現金タグ外の有価証券（Marketable Securities）の扱いが企業によって異なる
- 銀行・保険などの金融機関はそもそも事業会社のFCFベースDCFが適用できない

そのため、[日本語DCF感応度ツール](https://neuroboy.ai/ja/tools/dcf-sensitivity?utm_source=zenn) ではSEC EDGARから自動取得した全数値を **編集可能な入力欄として公開** し、前提（FCFF調整や有価証券の加算など）を上書きしたうえでURL共有や **FIN-01カートリッジでの深掘り分析** にそのまま引き継げる設計にしています。

---

## Claude Code / Cursor から SEC EDGAR XBRL を10秒で叩く

```bash
claude mcp add --transport http neuroboy https://neuroboy.ai/mcp
```

接続後、Claude Codeから以下のように実行できます。

```text
sec_xbrl_financials と live_market_quote を使って NVDA と MSFT の直近TTM FCF・純負債・希薄化後加重平均株式数を取得し、
WACC 8.0%〜10.0%、永久成長率 2.5%〜3.5% の5×5 DCF感応度表をPythonのDecimalで計算して。
```

### 無料ツール & カートリッジ

- 日本語DCF感応度シミュレーター: https://neuroboy.ai/ja/tools/dcf-sensitivity?utm_source=zenn
- 事前読込済みライブXBRLモデル: [NVDA](https://neuroboy.ai/dcf/nvda) / [AAPL](https://neuroboy.ai/dcf/aapl) / [MSFT](https://neuroboy.ai/dcf/msft)
- FIN-01（Wall St. Quant）カートリッジ詳細: https://neuroboy.ai/cartridge?id=fin_markets
- NEUROBOY 9Bを無料で試す: https://neuroboy.ai/?utm_source=zenn&utm_campaign=sec_dcf

※本記事およびツールは教育・研究およびソフトウェア開発の参考情報であり、特定銘柄の売買を推奨する投資助言ではありません。

---

## 関連記事（NEUROBOY 技術シリーズ）

- [なぜ70Bモデルではなく「9B常駐＋32MB LoRAカートリッジ5ms切替」を作ったのか](https://zenn.dev/neuroboy/articles/why-32mb-ai-cartridges-beat-70b)
- [Qwen3.5-9B + 32MB LoRAを5msで切り替えるローカルAIとClaude Code向け無料MCPサーバーを作った](https://zenn.dev/neuroboy/articles/neuroboy-9b-lora-cartridge-mcp)
- [Hyperliquidの隔離マージン清算価格と1時間ごとのFunding DriftをPythonとMCPでリアルタイム計算する](https://zenn.dev/neuroboy/articles/hyperliquid-liquidation-funding-drift-mcp)
