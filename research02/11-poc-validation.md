# 11 - PoC 驗證計畫 🆕

> 本章定義 Phase 0 的完整執行計畫：在投入開發資源前，先用統計方法驗證 SMC 策略在 BTC 5M 上是否具有可盈利的優勢。

## 11.1 為什麼需要 PoC？

```
問題：
  現有系統勝率天花板 = 39%
  新系統「預期」勝率 = 45-55%
  這個預期有統計依據嗎？→ 沒有。

風險：
  花 8-10 週開發 SMC 引擎
  → 回測後發現勝率依然 40%
  → 整個開發白費

PoC 的價值：
  花 2 週做手動統計驗證
  → 如果 SMC 在 BTC 5M 確實有優勢：繼續開發（有信心）
  → 如果沒有：省下 8 週開發時間，轉向其他策略
```

---

## 11.2 PoC 範圍

### 驗證的核心假設

| # | 假設 | 驗證方式 | 通過門檻 |
|---|------|---------|---------|
| H1 | OB 回測後延續原方向的機率 > 50% | 手動標記 + 統計 | ≥ 50%, p < 0.05 |
| H2 | OB + FVG 疊加的勝率 > 單一 OB | 子組分析 | 差距 ≥ 5% |
| H3 | 流動性掃除後反轉成功率 > 50% | 手動標記 + 統計 | ≥ 60% |
| H4 | Kill Zone 時段勝率 > 非 Kill Zone | 時段分組比較 | 差距 ≥ 5% |
| H5 | SMC 信號的 RR 分布能支持盈利 | 計算實際 RR 分布 | 平均 RR ≥ 1.5 |

### 不驗證的內容

- 完整系統的 PF（這是 Phase 3 的工作）
- 自動識別的準確度（這是 Phase 2 Gate 2 的工作）
- 實盤滑點影響（這是 Phase 4 的工作）

---

## 11.3 資料準備

### 資料來源

```
使用現有 90 天資料：
  期間：2025-12-29 ~ 2026-03-29
  時框：5M（主要標記時框）+ 1H/4H（方向確認）
  來源：scalping-trade 系統已下載的資料

資料分割：
  標記集：60 天（2025-12-29 ~ 2026-02-27）
  驗證集：30 天（2026-02-28 ~ 2026-03-29）
  → 在標記集上做所有統計
  → 在驗證集上確認統計結果是否穩定
```

### 市場環境分類

標記期間需記錄市場環境，後續可分析 SMC 在不同環境的表現：

```
環境 A：強趨勢（ADX > 30，日漲跌幅 > 2%）
環境 B：弱趨勢（ADX 20-30，日漲跌幅 1-2%）
環境 C：震盪（ADX < 20，日漲跌幅 < 1%）
```

---

## 11.4 標記工具設計

### 基於 history_viewer.py 的標記界面

```
需要的功能：

1. K 線圖顯示（5M + 可切換至 1H/4H）
2. 標記按鈕：
   - [Bullish OB] [Bearish OB]
   - [Bullish FVG] [Bearish FVG]
   - [BSL Sweep] [SSL Sweep]
   - [Bullish BOS] [Bearish BOS]
   - [Bullish CHoCH] [Bearish CHoCH]

3. 每個標記需記錄：
   - 類型（OB/FVG/Sweep/BOS/CHoCH）
   - 方向（bullish/bearish）
   - 價格區間（high, low）
   - 時間戳
   - 附註（可選）

4. 結果追蹤：
   - 對每個 OB/FVG 標記，追蹤後續 N 根棒的走勢
   - 記錄是否成功（價格回測後延續方向）
   - 記錄實際 RR（從回測點到實際高/低點）
```

### 標記資料格式

```json
{
  "marks": [
    {
      "id": "ob_001",
      "type": "order_block",
      "bias": "bullish",
      "high": 84500,
      "low": 84200,
      "mid": 84350,
      "timestamp": "2026-01-15T16:25:00Z",
      "bar_index": 1234,
      "has_fvg_overlap": true,
      "has_liquidity_sweep": true,
      "displacement_strength": "strong",
      "htf_bias_aligned": true,
      "in_kill_zone": true,
      "market_env": "B",
      "result": {
        "was_tested": true,
        "direction_continued": true,
        "actual_rr": 2.3,
        "bars_to_test": 45,
        "bars_to_tp": 78
      },
      "notes": "倫敦開盤，1H OB 帶大 FVG"
    }
  ]
}
```

---

## 11.5 標記方法論

### OB 標記規則

```
Step 1：在 4H/1H 圖上確認方向（BOS 方向）
Step 2：切換到 5M，找到位移前的最後反向 K 棒
Step 3：標記 OB 的 High/Low
Step 4：記錄屬性：
  - 有無 FVG 疊加
  - 有無前置流動性掃除
  - 位移強度（強/中/弱）
  - 是否在 Kill Zone
  - HTF 方向是否一致
Step 5：等待後續走勢，記錄結果：
  - 價格是否回測了 OB？
  - 回測後是否延續方向？
  - 實際 RR 是多少？
```

### 勝敗判定標準

```
OB 「勝利」定義：
  1. 價格進入 OB 區間（回測）
  2. 進入後，價格往 OB 方向至少移動 2R
     （R = OB.high - OB.low，即 OB 區間大小）
  3. 在達到 2R 之前，未穿越 OB 另一側
     （未被「無效化」）

OB 「失敗」定義：
  1. 價格進入 OB 後，往反方向穿越整個 OB
  2. 或價格根本沒有回測 OB（200 根棒內未觸及 → 標記為「未觸及」不計入統計）

OB 「中性」定義（不計入勝率）：
  1. 價格進入 OB 但沒有明確方向（在 OB 附近震盪）
  2. 200 根棒內未回測
```

### 流動性掃除標記規則

```
Step 1：識別明顯的 Swing High/Low 或 Equal High/Low
Step 2：觀察價格是否突破該水平
Step 3：突破後是否在 3 根棒內收盤回到原側
Step 4：記錄結果：
  - 掃除後是否出現 CHoCH？
  - 掃除後反轉是否成功（達到 2R）？
```

---

## 11.6 統計分析方法

### 11.6.1 勝率計算與顯著性檢定

```python
from scipy.stats import binom_test

def test_win_rate(wins, total, null_rate=0.50):
    """
    使用二項檢定測試勝率是否顯著高於 null_rate

    H0: 真實勝率 ≤ null_rate（SMC 沒有優勢）
    H1: 真實勝率 > null_rate（SMC 有優勢）

    Args:
        wins: 勝利次數
        total: 總樣本數
        null_rate: 原假設勝率（預設 50%）
    """
    win_rate = wins / total
    p_value = binom_test(wins, total, null_rate, alternative="greater")

    return {
        "win_rate": win_rate,
        "p_value": p_value,
        "significant": p_value < 0.05,
        "sample_size": total,
        "95_ci": wilson_ci(wins, total),  # 95% Wilson 信賴區間
    }

# 範例：
# 120 個 OB 中 68 個勝利
# test_win_rate(68, 120) → win_rate=56.7%, p=0.039, significant=True
```

### 11.6.2 組合效應分析

```python
def compare_groups(group_a_results, group_b_results):
    """
    比較兩組信號的勝率差異

    例：OB+FVG（group_a）vs 單獨 OB（group_b）
    使用 Fisher Exact Test 或 Chi-squared Test
    """
    from scipy.stats import fisher_exact

    # 建立 2x2 列聯表
    table = [
        [group_a_results["wins"], group_a_results["losses"]],
        [group_b_results["wins"], group_b_results["losses"]]
    ]
    odds_ratio, p_value = fisher_exact(table, alternative="greater")

    return {
        "group_a_win_rate": group_a_results["wins"] / group_a_results["total"],
        "group_b_win_rate": group_b_results["wins"] / group_b_results["total"],
        "difference": ...,
        "p_value": p_value,
        "significant": p_value < 0.05,
    }
```

### 11.6.3 RR 分布分析

```python
def analyze_rr_distribution(trades):
    """
    分析實際 RR 分布，確認是否支持盈利
    """
    rr_values = [t.actual_rr for t in trades if t.was_tested]

    return {
        "mean_rr": np.mean(rr_values),
        "median_rr": np.median(rr_values),
        "std_rr": np.std(rr_values),
        "pct_above_2r": sum(1 for r in rr_values if r >= 2.0) / len(rr_values),
        "pct_above_3r": sum(1 for r in rr_values if r >= 3.0) / len(rr_values),
    }
```

### 11.6.4 時段分析

```python
def analyze_by_session(marks):
    """
    按時段分組，比較勝率
    """
    sessions = {
        "asia": (8, 14),        # 台灣 08:00-14:00
        "london": (15, 19),     # 台灣 15:00-19:00
        "ny_open": (20, 23),    # 台灣 20:00-23:00
        "ny_close": (0, 2),     # 台灣 00:00-02:00
    }

    results = {}
    for name, (start, end) in sessions.items():
        session_marks = [m for m in marks if start <= m.hour < end]
        wins = sum(1 for m in session_marks if m.result.direction_continued)
        results[name] = test_win_rate(wins, len(session_marks))

    return results
```

---

## 11.7 Go / No-Go 決策框架

### Gate 1 決策表

```
最終決策基於以下矩陣：

                    OB 勝率 ≥ 50%    OB 勝率 < 50%
                    ─────────────     ─────────────
組合勝率 ≥ 55%     ✅ 強 Go           🟡 有條件 Go*
組合勝率 < 55%     🟡 有條件 Go*      ❌ No-Go

* 有條件 Go = 繼續 Phase 1，但在 Phase 2 加入額外驗證步驟
```

### Go 決策後的參數輸入

如果 PoC 通過，統計結果直接影響後續開發：

```
PoC 統計結果 → 開發參數設定

1. 實際勝率 → 決定 min_rr 設定
   若勝率 = 52%：min_rr 可設 1.5
   若勝率 = 47%：min_rr 需設 2.0

2. OB+FVG 組合優勢 → 決定 fvg_overlap_bonus 權重
   若差距 > 10%：bonus = 高權重（+2 分）
   若差距 5-10%：bonus = 中權重（+1 分）

3. Kill Zone 時段效應 → 決定時段設定
   若差距顯著：沿用 Forex Kill Zone
   若差距不顯著：取消或調整時段限制

4. RR 分布 → 決定 TP 策略
   若平均 RR > 3.0：可使用更遠的 TP
   若平均 RR < 2.0：需更保守的 TP 設定
```

### No-Go 決策後的備選方案

```
如果 PoC 未通過（SMC 在 BTC 5M 無顯著優勢）：

方案 A：嘗試更長時框
  → 在 15M 或 1H 上重做 PoC
  → SMC 在更長時框可能更有效（機構操縱更明顯）

方案 B：混合策略
  → 保留 SMC 的方向判斷（HTF 偏向）
  → 但進場仍使用改良版指標（RSI + 結構確認）
  → 結合兩者的優點

方案 C：Volume Profile 策略
  → 使用 VPVR（Volume Profile Visible Range）
  → 識別高成交量節點作為 POI
  → 完全不同的方法論

方案 D：改善現有系統
  → 放棄 SMC，但應用本研究的風控改進
  → 多層級回撤管理
  → 動態縮倉
  → 更嚴格的過濾
  → 目標：將現有 PF 0.792 提升至 > 1.0
```

---

## 11.8 時間表

```
Week 0:
  Day 1-2: 建立標記工具
  Day 3-5: 開始手動標記（目標：每日 50 個標記）

Week 1:
  Day 1-5: 繼續標記（累計 300-400 個標記）
  Day 5: 初步統計分析

Week 2:
  Day 1-2: 完成標記（驗證集）
  Day 3-4: 完整統計分析 + 報告撰寫
  Day 5: Gate 1 決策會議
```

---

## 11.9 交付物

Phase 0 結束時需產出：

```
1. 標記資料集（JSON）
   - 至少 500 個標記
   - 含 200+ OB、200+ FVG、100+ 流動性掃除

2. 統計分析報告
   - 各元素獨立勝率
   - 組合勝率
   - 時段分析
   - RR 分布
   - 所有 p-value

3. Go/No-Go 決策文件
   - 決策結果
   - 依據
   - 下一步行動計畫
```

---

**下一章：** [12 - Look-ahead Bias 防護](12-lookahead-protection.md)
