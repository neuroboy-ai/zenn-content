---
title: "Hyperliquidの隔離マージン清算価格と1時間ごとのFunding DriftをPythonとMCPでリアルタイム計算する"
emoji: "⚡"
type: "tech"
topics: ["crypto", "python", "mcp", "quant", "defi"]
published: true
---

## エントリー時の「静的清算価格」だけを信じると起きること

無期限先物（Perps）のポジションを持つとき、多くの人はエントリー直後に表示される清算価格（Liquidation Price）だけを確認して終わります。

しかし、**1時間ごとにFunding（資金調達率）が精算されるHyperliquid** では、年率40%クラスの過熱相場になると **Fundingの支払側（例：正のFunding時のロング）ではMark価格が1ドルも動かなくても、毎時間あなたの清算価格が現在価格に向かって歩み寄ってきます**。

:::message
**この記事とあわせて使える無料ツール（APIキー不要・読み取り専用）**
- Hyperliquid 清算価格 & Funding Drift 計算機: https://neuroboy.ai/tools/hyperliquid-liquidation?utm_source=zenn
- Hyperliquid Funding Carry 計算機: https://neuroboy.ai/tools/hyperliquid-funding?utm_source=zenn
- Hyperliquid専門カートリッジ `HIP3-06`: https://neuroboy.ai/cartridge?id=hip3_quant
:::

---

## Hyperliquid 隔離マージン（Isolated）の即時清算価格の式

Hyperliquidのベースティアにおける維持証拠金率（MMR）は、最大レバレッジ時の初期証拠金率の半分です。

- `MMR = 1 / (2 * Max_Leverage)`
- 例：最大40倍ペア（BTCベースティア）なら `MMR = 1.25%`、最大20倍ペアなら `MMR = 2.5%`

エントリー価格 $P_0$、レバレッジ $L$、方向 $s \in \{+1 \text{ (Long)}, -1 \text{ (Short)}\}$ の隔離ポジションにおける即時清算価格は以下の通りです（清算トリガーはMark価格）。

```text
Initial_Margin  = Notional / L
Side_Move_Ratio = (1 / L - MMR) / (1 - s * MMR)
Instant_Liq_Px  = P_0 * (1 - s * Side_Move_Ratio)
```

例えば最大40倍ペア（`MMR = 1.25%`）で **10倍の隔離ロング** を建てた場合、清算までのバッファは10%ではなく **`8.86%`** です。ここまでがエントリー直後の静的な数字です。

---

## 毎時間バッファを削る「Hourly Funding Drift」と清算価格の推移

Hyperliquidは **1時間ごと（年間8,760回）** にオラクル価格ベースのノショナルに対してFundingを精算します。隔離ポジションでは、追加担保を入れない限り支払ったFundingがそのまま隔離証拠金から差し引かれます（※以下のPython例はノショナルと1時間Funding率が一定と仮定した近似モデルです）。

```python
from decimal import Decimal

entry_px     = Decimal("100")      # エントリー価格 $100
notional     = Decimal("100000")   # $100,000 ポジション
leverage     = Decimal("10")
mmr          = Decimal("0.0125")   # 40xペアのベースMMR (1.25%)
funding_1h   = Decimal("0.00005")  # 0.005%/h (~43.8% APR)
days         = Decimal("14")
side         = Decimal("1")        # +1 long, -1 short

initial_margin     = notional / leverage
maint_margin       = notional * mmr
initial_buffer     = initial_margin - maint_margin
funding_cashflow   = side * notional * funding_1h * (Decimal("24") * days)
effective_margin   = initial_margin - funding_cashflow

instant_move = (Decimal("1") / leverage - mmr) / (Decimal("1") - side * mmr)
drifted_move = (effective_margin / notional - mmr) / (Decimal("1") - side * mmr)
instant_liq  = entry_px * (Decimal("1") - side * instant_move)
drifted_liq  = entry_px * (Decimal("1") - side * drifted_move)
margin_eroded_pct = (funding_cashflow / initial_margin) * Decimal("100")
buffer_eroded_pct = (funding_cashflow / initial_buffer) * Decimal("100")

print(f"14日間の累積Funding支払: ${funding_cashflow:,.2f} (初期証拠金の{margin_eroded_pct:.2f}% / 清算バッファの{buffer_eroded_pct:.2f}%)")
print(f"即時清算価格: ${instant_liq:.2f} -> 14日後清算価格: ${drifted_liq:.2f}")
```

1時間Fundingが `0.005%`（年率約43.8%）で14日間続くと、40倍ペアの10倍隔離ロングはノショナルの **1.68%**（`$1,680`）をFundingだけで支払います。これは初期証拠金の `16.80%`、維持証拠金を差し引いた **実質的な清算バッファ（`$8,750`）の `19.20%`（約5分の1）** に相当し、Mark価格が完全に横ばいでも清算価格は **`$91.14` → `$92.84`** へ切り上がります。

> 静的な清算計算機は「保有時間ゼロ」を仮定しています。清算自体はMark価格で発動しますが、実際の運用ではFunding Driftによるバッファ侵食に加え、急変時に薄いL2板で成行クローズする際のスリッページも同時に見る必要があります。

---

## Claude Code / Cursor から Hyperliquid の生データ（Mark・Funding・L2板）をMCPで取得する

NEUROBOYの無料Streamable HTTP MCPサーバー（`https://neuroboy.ai/mcp`）は、Hyperliquidの読み取り専用ツール3種をAPIキー不要で提供しています。

- `hyperliquid_perp_ctx`: 全PerpのMark価格、現在1h Funding、Open Interest、出来高
- `hyperliquid_l2_book`: L2オーダーブックの厚み（成行スリッページ・板を食い上がる約定計算用）
- `hyperliquid_funding_history`: 過去の時間別Funding履歴

### 10秒で接続

```bash
claude mcp add --transport http neuroboy https://neuroboy.ai/mcp
```

接続後、そのままリアルタイム分析を指示できます。

```text
hyperliquid_perp_ctx と hyperliquid_l2_book を使って、BTCとHYPEの現在Mark価格・1h Funding（年率換算）・
$500k成行売却時の板スリッページを計算し、10倍隔離ロングを7日間保有したときのFunding Drift後清算価格を出して。
```

### 無料ツール & HIP3-06 カートリッジ

- Hyperliquid 清算・Funding Drift計算機: https://neuroboy.ai/tools/hyperliquid-liquidation?utm_source=zenn
- Hyperliquid Funding Carry計算機: https://neuroboy.ai/tools/hyperliquid-funding?utm_source=zenn
- HIP3-06（Hyperliquid Quant）カートリッジ詳細: https://neuroboy.ai/cartridge?id=hip3_quant
- NEUROBOY 9Bを無料で試す: https://neuroboy.ai/?utm_source=zenn&utm_campaign=hyperliquid

※本記事およびツールは教育・分析リファレンス目的であり、投資助言ではありません。レバレッジ無期限先物は元本を急速に失うリスクがあるため、実際の証拠金ティアは取引所公式画面で必ず確認してください。

---

## 関連記事（NEUROBOY 技術シリーズ）

- [なぜ70Bモデルではなく「9B常駐＋32MB LoRAカートリッジ5ms切替」を作ったのか](https://zenn.dev/neuroboy/articles/why-32mb-ai-cartridges-beat-70b)
- [Qwen3.5-9B + 32MB LoRAを5msで切り替えるローカルAIとClaude Code向け無料MCPサーバーを作った](https://zenn.dev/neuroboy/articles/neuroboy-9b-lora-cartridge-mcp)
- [LLMの数値捏造を防ぐ米国株DCFパイプライン：SEC EDGAR XBRL × 5×5 WACC感応度グリッドをMCPで自動化する](https://zenn.dev/neuroboy/articles/sec-edgar-xbrl-dcf-sensitivity-mcp)
