# 10 - 演算法轉換規範 🆕

> 本章將 SMC 的「主觀判斷」轉換為「精確數值定義」，供開發時作為實作規範。

## 10.1 設計原則

```
原則 1：寧缺勿濫
  → 嚴格門檻，寧可漏掉好信號，也不要錯誤識別
  → 機器的優勢是紀律，不是直覺

原則 2：可回測
  → 每個規則必須能在歷史資料上機械化執行，不依賴任何人工判斷

原則 3：可調參
  → 每個數值門檻都是可調參數，記錄在 smc_params.json 中
  → 優化時可系統性搜索
```

---

## 10.2 Swing High / Swing Low

**人工判斷：** 「一眼看出」的明顯波峰/波谷

**演算法定義：**

```python
def is_swing_high(klines, index, n):
    """
    Swing High 定義：
    klines[index].high 是前後各 n 根 K 棒中的最高點

    參數：
      n = 3（預設）→ 前後各 3 根
      即 klines[index].high > max(klines[i-n:i].high) AND
         klines[index].high > max(klines[i+1:i+n+1].high)

    注意：
      - 回測中，必須等 i+n 根棒都收盤後才能確認
      - 即 Swing 有 n 根棒的確認延遲
    """
    bar = klines[index]
    left = klines[max(0, index-n):index]
    right = klines[index+1:index+1+n]

    if len(right) < n:
        return False  # 尚未有足夠的右側確認

    return (
        all(bar.high > b.high for b in left) and
        all(bar.high > b.high for b in right)
    )

# Swing Low 完全對稱（用 .low 比較）
```

| 參數 | 預設值 | 範圍 | 影響 |
|------|--------|------|------|
| n | 3 | 2-5 | 越大越少 Swing 但更可靠 |

---

## 10.3 BOS（Break of Structure）

**人工判斷：** 收盤價「清晰地」突破前期高/低點

**演算法定義：**

```python
def detect_bos(klines, swings, bias):
    """
    Bullish BOS：
      當前 K 棒實體收盤 > 最近的 Swing High 的 high
      （不是影線！必須是收盤價）

    Bearish BOS：
      當前 K 棒實體收盤 < 最近的 Swing Low 的 low

    額外條件（可選）：
      突破幅度 ≥ 突破點的 0.05%（避免微小突破的假信號）
    """
    recent_swing_high = get_most_recent_swing_high(swings)

    if klines[-1].close > recent_swing_high.high:
        penetration = (klines[-1].close - recent_swing_high.high) / recent_swing_high.high
        if penetration >= 0.0005:  # 0.05% 最低突破幅度
            return BOS(type="bullish", price=klines[-1].close, ...)

    return None
```

| 參數 | 預設值 | 說明 |
|------|--------|------|
| bos_require_close | True | 必須收盤價突破 |
| bos_min_penetration_pct | 0.05% | 最低突破幅度 |

---

## 10.4 CHoCH（Change of Character）

**人工判斷：** 趨勢中「第一次」突破反方向的 Swing

**演算法定義：**

```python
def detect_choch(klines, swings, current_bias):
    """
    在上升趨勢（current_bias=bullish）中：
      CHoCH = 收盤跌破最近的 Swing Low

    在下降趨勢（current_bias=bearish）中：
      CHoCH = 收盤突破最近的 Swing High

    CHoCH 與 BOS 的區別：
      BOS 是順趨勢突破 → 趨勢延續
      CHoCH 是逆趨勢突破 → 趨勢可能反轉

    判斷邏輯：
      1. 確認當前趨勢方向（最近的 BOS 方向）
      2. 找到該方向中最近的反向 Swing
      3. 檢查是否被收盤價突破
    """
```

**邊界情況處理：**

```
情況 1：連續多個 CHoCH 出現
  → 只取第一個，後續的視為 BOS（因為方向已改變）

情況 2：CHoCH 後立即被反方向 BOS 否定
  → CHoCH 無效化，恢復原趨勢方向

情況 3：在整理區間中反覆出現 CHoCH
  → ADX < 20 過濾會攔截大部分此類情況
  → 額外規則：若 10 根棒內出現 ≥ 2 次 CHoCH，標記為「震盪」，不交易
```

---

## 10.5 Order Block

**人工判斷：** 「位移前最後的反向 K 棒」

**演算法定義：**

```python
def find_bullish_ob(klines, index_of_displacement_start, atr):
    """
    Bullish OB 識別步驟：

    1. 從位移起點往前回溯
    2. 找到連續的看空棒（close < open）
    3. 允許包含 Doji（|close-open| < 0.1% × price）
    4. 最多回溯 3 根

    OB 邊界：
      OB.high = 最遠那根看空棒的最高價
      OB.low  = 最近那根看空棒的最低價（靠近位移的那根）
      OB.mid  = (OB.high + OB.low) / 2
    """
    ob_bars = []
    i = index_of_displacement_start - 1

    while i >= 0 and len(ob_bars) < 3:
        bar = klines[i]
        is_bearish = bar.close < bar.open
        is_doji = abs(bar.close - bar.open) / bar.open < 0.001

        if is_bearish or is_doji:
            ob_bars.append(bar)
            i -= 1
        else:
            break  # 遇到看多棒，停止

    if len(ob_bars) == 0:
        return None

    return OrderBlock(
        high=max(b.high for b in ob_bars),
        low=min(b.low for b in ob_bars),
        mid=(max(b.high for b in ob_bars) + min(b.low for b in ob_bars)) / 2,
        candle_count=len(ob_bars),
        bar_index=i + 1,  # OB 起始 index
        bias="bullish"
    )
```

### OB 有效性驗證完整規則

```python
def validate_ob(ob, klines, atr):
    """
    OB 必須滿足所有以下條件才算有效：
    """
    checks = {
        # 1. 位移有效
        "displacement_valid": validate_displacement(ob, klines, atr).is_valid,

        # 2. 位移造成 BOS
        "caused_bos": check_bos_after(ob, klines),

        # 3. 未被緩解
        "unmitigated": not check_price_entered_ob(ob, klines),

        # 4. 未過期（200 根棒內）
        "not_expired": (current_bar_index - ob.bar_index) <= 200,

        # 5. OB 棒數 ≤ 3
        "valid_size": ob.candle_count <= 3,

        # 6. OB 區間大小合理（不超過 3×ATR）
        "reasonable_range": (ob.high - ob.low) <= 3.0 * atr,
    }

    return all(checks.values()), checks
```

---

## 10.6 FVG（Fair Value Gap）

**人工判斷：** 三棒組合，中間棒的快速移動造成缺口

**演算法定義：**

```python
def find_bullish_fvg(bar1, bar2, bar3, atr):
    """
    Bullish FVG 條件：
      bar1.high < bar3.low
      → bar1.high 到 bar3.low 之間的空間 = FVG

    品質過濾：
      1. FVG 大小 ≥ 0.5 × ATR
      2. bar2（中間棒）實體 ≥ 0.5 × ATR
      3. bar2 不是 Doji（實體 ≥ 0.1 × ATR）
    """
    fvg_size = bar3.low - bar1.high

    if fvg_size <= 0:
        return None  # 沒有缺口

    if fvg_size < 0.5 * atr:
        return None  # FVG 太小

    bar2_body = abs(bar2.close - bar2.open)
    if bar2_body < 0.5 * atr:
        return None  # 中間棒位移不夠強

    if bar2_body < 0.1 * atr:
        return None  # 中間棒是 Doji，不算真正位移

    return FVG(
        upper=bar3.low,
        lower=bar1.high,
        mid=(bar3.low + bar1.high) / 2,
        bias="bullish",
        atr_size=fvg_size / atr,
    )
```

### FVG 填補狀態追蹤

```python
def update_fvg_fill_status(fvg, new_bar):
    """
    Bullish FVG 填補判斷：
      完全填補：new_bar.low ≤ fvg.lower（價格回到 FVG 下緣以下）
      部分填補：new_bar.low ≤ fvg.mid（價格進入 FVG 50%）
      未填補：new_bar.low > fvg.upper（價格未進入 FVG）

    交易邏輯：
      第一次進入 FVG = 進場機會
      完全填補後 = FVG 失效
    """
```

---

## 10.7 流動性掃除

**人工判斷：** 「假突破明顯的高/低點後快速反轉」

**演算法定義：**

```python
def detect_sell_side_sweep(klines, swing_lows, atr, lookback=10):
    """
    賣方流動性掃除（SSL Sweep）：
    散戶做多的止損被掃出

    條件（全部滿足）：
    1. 最近 lookback 根棒內，有 K 棒影線跌破 Swing Low
    2. 跌破幅度 ≥ 0.1 × ATR 且 ≤ 1.5 × ATR
    3. 同一根或下 3 根 K 棒內，實體收盤回到 Swing Low 上方
    4. 後續出現看多 CHoCH（最終確認）
    """
    for swing_low in recent_swing_lows(swing_lows, lookback):
        for i in range(len(klines) - lookback, len(klines)):
            bar = klines[i]

            # 檢查是否跌破
            penetration = swing_low.price - bar.low
            if penetration < 0.1 * atr or penetration > 1.5 * atr:
                continue

            # 檢查回收
            recovery_window = klines[i:i+4]  # 含當前棒共 4 根
            for j, recovery_bar in enumerate(recovery_window):
                if recovery_bar.close > swing_low.price:
                    # 掃除成立
                    grade = "A" if j == 0 else ("B" if j == 1 else "C")
                    return LiquiditySweep(
                        type="sell_side",
                        swept_price=swing_low.price,
                        actual_low=bar.low,
                        bar_index=i,
                        grade=grade,
                    )

    return None
```

---

## 10.8 多時框偏向判斷

**人工判斷：** 「4H 在漲」

**演算法定義：**

```python
def get_htf_bias(klines_4h, klines_1h):
    """
    偏向判斷邏輯：

    Bullish：
      4H 最近 BOS 方向為 bullish
      AND（1H 方向也是 bullish OR 1H 在 4H OB/FVG 附近出現 CHoCH 轉多）

    Bearish：
      4H 最近 BOS 方向為 bearish
      AND（1H 方向也是 bearish OR 1H 在 4H OB/FVG 附近出現 CHoCH 轉空）

    Neutral（不交易）：
      4H 最近事件是 CHoCH 但無後續 BOS 確認
      OR 4H 在 CHoCH 後 10 根棒內（等待方向確認期）
      OR 4H 與 1H 方向衝突且無解決跡象
      OR 震盪標記（10 根棒內 ≥ 2 次 CHoCH）
    """
```

---

## 10.9 信號評分量化

```python
def score_signal(bias, poi, ltf_confirmation, sl_tp, context):
    score = 0

    # +2: 4H BOS 方向確認
    if context.htf_4h_bias == bias and context.htf_4h_latest_event == "bos":
        score += 2

    # +1: 1H 方向一致
    if context.htf_1h_bias == bias:
        score += 1

    # +2: HTF OB（未緩解，第一次回測）
    if poi.type == "order_block" and not poi.is_mitigated and poi.test_count == 0:
        score += 2

    # +1: HTF FVG 疊加
    if poi.has_fvg_overlap:
        score += 1

    # +1: 流動性掃除
    if ltf_confirmation.has_liquidity_sweep:
        score += 1

    # +1: 5M CHoCH 確認
    if ltf_confirmation.has_choch:
        score += 1

    # +1: 在 Kill Zone 時段
    if context.is_kill_zone:
        score += 1

    # +1: POI 在 OTE 區間（62-79%）
    if 0.62 <= poi.fib_level <= 0.79:
        score += 1

    return score  # 0-10
```

---

## 10.10 參數總覽

以下是所有可調參數的完整列表，供優化器使用：

| 模組 | 參數 | 預設值 | 搜索範圍 | 說明 |
|------|------|--------|---------|------|
| Swing | n | 3 | 2-5 | Swing 確認棒數 |
| BOS | min_penetration_pct | 0.05% | 0.01-0.1% | 最低突破幅度 |
| OB | max_consecutive_bars | 3 | 1-5 | OB 最大棒數 |
| OB | max_age_bars | 200 | 100-500 | OB 有效期 |
| Displacement | min_total_move_atr | 1.5 | 1.0-3.0 | 位移最低幅度 |
| Displacement | min_single_bar_atr | 0.8 | 0.5-1.5 | 單棒最低強度 |
| Displacement | max_bars | 3 | 1-5 | 位移最大棒數 |
| FVG | min_size_atr_mult | 0.5 | 0.3-1.0 | FVG 最小尺寸 |
| FVG | min_mid_bar_body_atr | 0.5 | 0.3-1.0 | 中間棒最低實體 |
| Sweep | min_penetration_atr | 0.1 | 0.05-0.3 | 掃除最低突破 |
| Sweep | max_penetration_atr | 1.5 | 1.0-3.0 | 掃除最大突破 |
| Sweep | max_recovery_bars | 3 | 1-5 | 回收最大棒數 |
| Signal | min_rr | 2.0 | 1.5-3.0 | 最低 RR |
| Signal | min_score | 6 | 5-8 | 最低信號評分 |
| SL | buffer_atr_mult | 0.3 | 0.1-0.5 | SL Buffer |
| SL | max_atr_mult | 2.5 | 2.0-3.5 | SL 上限 |
| SL | min_atr_mult | 1.5 | 1.0-2.0 | SL 下限 |

---

**下一章：** [11 - PoC 驗證計畫](11-poc-validation.md)
