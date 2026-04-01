# 12 - Look-ahead Bias 防護 🆕

> 本章專門討論回測中的「未來資料洩漏」問題，這是量化交易回測中最常見也最致命的陷阱。

## 12.1 什麼是 Look-ahead Bias？

```
Look-ahead Bias（未來資料偏誤）：
  回測中使用了「在該時間點尚不可知」的未來資料來做決策。

後果：
  回測結果虛假繁榮，實盤無法複製。

經典例子：
  「在 5M K 棒 #100 的時間點，使用了 4H K 棒的收盤價，
   但該 4H K 棒要到 5M #148 才會收盤。」
  → 等於你在下午 1 點就知道了下午 4 點的結果
```

---

## 12.2 本系統中的 Look-ahead 風險點

### 風險清單

| # | 風險點 | 嚴重度 | 說明 |
|---|--------|-------|------|
| LA-1 | HTF K 棒尚未收盤 | 🔴 高 | 4H 棒收盤前的 OHLC 會變化 |
| LA-2 | Swing 確認延遲 | 🔴 高 | Swing 需要 N 根後續棒確認 |
| LA-3 | BOS 收盤確認 | 🟡 中 | BOS 需要收盤價突破 |
| LA-4 | OB 位移確認 | 🟡 中 | 位移需要後續棒完成 |
| LA-5 | FVG 三棒確認 | 🟢 低 | 需要三棒都收盤 |
| LA-6 | 流動性掃除回收 | 🔴 高 | 回收需要後續棒確認 |
| LA-7 | ATR 計算 | 🟡 中 | ATR 不應包含當前未收盤棒 |

---

## 12.3 逐一解決方案

### LA-1: HTF K 棒尚未收盤

**問題：**
```
5M K 棒在 16:25 UTC 收盤
4H K 棒 16:00-20:00 正在進行中
此時 4H 的 high/low/close 都尚未確定

如果在 16:25 使用 4H 棒的 close → Look-ahead!
```

**解決方案：** MultiTimeframeSync（見 Ch07 §7.3）

```python
# 只使用已完成收盤的 HTF 棒
available_4h = [bar for bar in data_4h if bar.close_time < current_5m.open_time]
```

**驗證測試：**
```python
def test_la1_htf_candle():
    # 在任意 5M 時間點，確認最後使用的 4H 棒已完成
    for bar_5m in data_5m:
        htf = sync.get_available_htf_data(bar_5m)
        if htf["4h"]:
            last_4h = htf["4h"][-1]
            assert last_4h.close_time < bar_5m.open_time, \
                f"LA-1 violation at {bar_5m.open_time}: " \
                f"using 4H bar closing at {last_4h.close_time}"
```

---

### LA-2: Swing 確認延遲

**問題：**
```
Swing High 定義：前後各 N 根棒的最高點
但在 bar[i] 被判定為 Swing High 時，
需要 bar[i+1] 到 bar[i+N] 都已收盤

如果在 bar[i] 時就標記為 Swing High → Look-ahead!
```

**解決方案：** 延遲確認

```python
class SwingDetector:
    def __init__(self, n=3):
        self.n = n
        self.confirmed_swings = []

    def update(self, klines, current_index):
        """
        只有在 current_index 時，才能確認 current_index - n 的 Swing

        即：Swing 有 n 根棒的確認延遲
        """
        check_index = current_index - self.n

        if check_index < self.n:
            return  # 左側不夠

        # 此時 check_index 的左右各 n 根都已收盤
        if self._is_swing_high(klines, check_index, self.n):
            self.confirmed_swings.append(
                Swing("high", check_index, klines[check_index].high)
            )

        if self._is_swing_low(klines, check_index, self.n):
            self.confirmed_swings.append(
                Swing("low", check_index, klines[check_index].low)
            )
```

**驗證測試：**
```python
def test_la2_swing_delay():
    detector = SwingDetector(n=3)
    for i in range(len(data_5m)):
        detector.update(data_5m, i)
        for swing in detector.confirmed_swings:
            # 每個確認的 Swing 必須在 n 根棒之前
            assert swing.bar_index <= i - detector.n, \
                f"LA-2 violation: Swing at {swing.bar_index} " \
                f"confirmed at {i}, but needs delay of {detector.n}"
```

---

### LA-3: BOS 收盤確認

**問題：**
```
BOS 要求「收盤價突破」
但如果在盤中（K 棒未收盤時）就判定 BOS → Look-ahead!
因為最終收盤價可能回到突破點以下
```

**解決方案：** 只在 K 棒收盤後判斷 BOS

```python
def check_bos(klines, current_index):
    """
    只使用 klines[current_index - 1] 的收盤價判斷
    （上一根已收盤的 K 棒）

    klines[current_index] 是當前棒，可能尚未收盤
    """
    last_closed = klines[current_index - 1]
    # ...用 last_closed.close 判斷 BOS
```

---

### LA-4: OB 位移確認

**問題：**
```
OB 的有效性需要「後續位移」
但位移需要 1-3 根棒完成
如果在位移棒尚未全部收盤時就標記 OB → Look-ahead!
```

**解決方案：** OB 確認時間 = 最後一根位移棒收盤時

```python
def confirm_ob(klines, ob_candidate, current_index):
    """
    OB 確認流程：
    1. 候選 OB 在 bar[x] 識別
    2. 位移棒在 bar[x+1] ~ bar[x+3]
    3. 最早可確認 OB 的時間 = bar[x+3] 收盤後 = bar[x+4] 開盤

    即：OB 有至少 4 根棒的延遲
    """
    displacement_end = ob_candidate.bar_index + ob_candidate.candle_count + 3
    if current_index < displacement_end:
        return False  # 尚未可確認

    # 驗證位移
    return validate_displacement(ob_candidate, klines, ...).is_valid
```

---

### LA-5: FVG 三棒確認

**風險較低，但仍需注意：**

```python
def check_fvg(klines, current_index):
    """
    FVG 需要三棒都收盤
    最早可識別 FVG 的時間 = 棒3 收盤後 = 棒4 開盤

    使用 klines[i-3], klines[i-2], klines[i-1]
    （三根都已收盤）
    """
    bar1 = klines[current_index - 3]
    bar2 = klines[current_index - 2]
    bar3 = klines[current_index - 1]
    # ...判斷 FVG
```

---

### LA-6: 流動性掃除回收確認

**問題：**
```
流動性掃除 = 突破 + 回收
回收需要 1-3 根棒確認
如果在回收棒尚未收盤時就判定掃除 → Look-ahead!
```

**解決方案：**

```python
def confirm_liquidity_sweep(klines, current_index):
    """
    掃除確認需要回收棒收盤

    A 級掃除（同棒回收）：棒[x] 收盤後即可確認
    B 級掃除（下棒回收）：棒[x+1] 收盤後確認
    C 級掃除（2-3 棒回收）：棒[x+2/3] 收盤後確認

    → 最早可確認 = 回收棒收盤 + 1 根棒延遲（安全邊際）
    """
```

---

### LA-7: ATR 計算

**問題：**
```
ATR(14) 使用最近 14 根 K 棒的 True Range
如果包含當前未收盤的 K 棒 → 微小的 Look-ahead
```

**解決方案：**

```python
def get_current_atr(klines, current_index, period=14):
    """
    ATR 只使用已收盤的 K 棒計算
    使用 klines[current_index - period : current_index]
    不包含 klines[current_index]（當前棒）
    """
    closed_bars = klines[current_index - period : current_index]
    true_ranges = [calc_true_range(b, closed_bars[i-1]) for i, b in enumerate(closed_bars[1:], 1)]
    return sum(true_ranges) / len(true_ranges)
```

---

## 12.4 回測引擎防護機制

### 資料存取控制器

```python
class DataAccessController:
    """
    封裝資料存取，強制執行 Look-ahead 防護。
    所有模組必須通過此控制器存取資料。
    """

    def __init__(self, all_data):
        self._data = all_data
        self._current_index = 0
        self._access_log = []  # 記錄所有存取，用於事後審計

    def set_current_index(self, index):
        self._current_index = index

    def get_klines(self, timeframe, count):
        """
        返回截至當前時間的已收盤 K 棒
        """
        available = [
            bar for bar in self._data[timeframe]
            if bar.close_time < self._get_current_open_time()
        ]

        self._access_log.append({
            "current_index": self._current_index,
            "timeframe": timeframe,
            "requested": count,
            "returned": len(available[-count:]),
            "latest_bar_close": available[-1].close_time if available else None,
        })

        return available[-count:]

    def audit(self):
        """
        事後審計：確認所有存取都沒有 Look-ahead
        """
        violations = []
        for log in self._access_log:
            current_time = self._data["5m"][log["current_index"]].open_time
            if log["latest_bar_close"] and log["latest_bar_close"] >= current_time:
                violations.append(log)
        return violations
```

---

## 12.5 測試框架

### 自動化 Look-ahead 測試套件

```python
class LookaheadTestSuite:
    """
    在完整回測後執行，驗證沒有 Look-ahead Bias
    """

    def test_all(self, backtest_results, data_controller):
        tests = [
            self.test_htf_timing,
            self.test_swing_delay,
            self.test_ob_confirmation_delay,
            self.test_fvg_timing,
            self.test_sweep_confirmation,
            self.test_atr_timing,
            self.test_signal_timing,
        ]

        results = {}
        for test in tests:
            name = test.__name__
            try:
                test(backtest_results, data_controller)
                results[name] = "PASSED ✅"
            except AssertionError as e:
                results[name] = f"FAILED ❌: {e}"

        return results

    def test_signal_timing(self, results, controller):
        """
        終極測試：每個交易信號的所有輸入資料，
        都必須在信號生成時間之前已確定。
        """
        for trade in results.trades:
            signal = trade.signal
            signal_time = signal.timestamp

            # 檢查 HTF 偏向使用的最新 4H 棒
            assert signal.htf_latest_4h_close < signal_time

            # 檢查 POI（OB/FVG）的確認時間
            assert signal.poi.confirmed_at < signal_time

            # 檢查 LTF 確認的時間
            assert signal.ltf_confirmation.confirmed_at < signal_time

            # 檢查 ATR 計算時間
            assert signal.atr_calculated_at < signal_time
```

### 壓力測試：隨機時間點檢查

```python
def stress_test_lookahead(backtest_engine, data, n_checks=100):
    """
    隨機選擇 N 個時間點，檢查系統在該時間點的所有決策輸入。
    """
    import random

    indices = random.sample(range(len(data["5m"])), n_checks)
    violations = []

    for idx in indices:
        snapshot = backtest_engine.get_state_at(idx)

        # 檢查該時間點的所有狀態
        for ob in snapshot.active_obs:
            if ob.confirmed_at >= data["5m"][idx].open_time:
                violations.append(f"OB {ob.id} confirmed in future at idx {idx}")

        for fvg in snapshot.active_fvgs:
            if fvg.bar3_close_time >= data["5m"][idx].open_time:
                violations.append(f"FVG {fvg.id} bar3 not yet closed at idx {idx}")

    return violations
```

---

## 12.6 開發流程中的防護措施

```
1. Code Review 檢查清單：
   ☐ 是否所有 HTF 資料存取都通過 DataAccessController？
   ☐ Swing 確認是否有 N 根棒延遲？
   ☐ OB 確認是否等待位移棒全部收盤？
   ☐ ATR 計算是否排除當前棒？
   ☐ 新增的任何資料存取是否有時間邊界檢查？

2. 每次回測後自動執行 LookaheadTestSuite

3. 回測結果報告中包含 Look-ahead 審計結果

4. 若任何 Look-ahead 測試未通過 → 回測結果無效
```

---

**返回** [README](../README.md)
