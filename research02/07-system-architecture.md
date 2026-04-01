# 07 - 新系統架構設計

## 7.1 系統概覽

新系統採用**模組化架構**，每個模組負責單一職責，便於獨立測試和替換。

```
┌─────────────────────────────────────────────────────────┐
│                    SMC Scalping System v2               │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [資料層]          [分析層]          [決策層]            │
│  ┌──────────┐    ┌──────────┐    ┌──────────────┐     │
│  │ Data     │    │ Market   │    │ Signal       │     │
│  │ Fetcher  │ →  │ Structure│ →  │ Engine       │ →   │
│  │          │    │ Analyzer │    │              │     │
│  └──────────┘    └──────────┘    └──────────────┘     │
│                                          ↓              │
│  [執行層]          [監控層]          [過濾層]            │
│  ┌──────────┐    ┌──────────┐    ┌──────────────┐     │
│  │ Order    │ ←  │ Position │ ←  │ Trade Filter │     │
│  │ Manager  │    │ Manager  │    │ & Validator  │     │
│  └──────────┘    └──────────┘    └──────────────┘     │
│                                                         │
│  [工具層]                                               │
│  ┌──────────┐    ┌──────────┐    ┌──────────────┐     │
│  │ Backtest │    │ Optimizer│    │ Dashboard    │     │
│  │ Engine   │    │          │    │ / Visualizer │     │
│  └──────────┘    └──────────┘    └──────────────┘     │
└─────────────────────────────────────────────────────────┘
```

---

## 7.2 核心模組設計

### Module 1: Data Fetcher（沿用現有）

**職責：** 從 Binance 取得多時框 K 線資料

```python
# 輸入
symbol = "BTCUSDT"
timeframes = ["1d", "4h", "1h", "5m"]
lookback_bars = 500  # 每個時框取 500 根

# 輸出
{
    "1d": [...],   # 500 根日 K
    "4h": [...],   # 500 根 4H K
    "1h": [...],   # 500 根 1H K
    "5m": [...],   # 500 根 5M K
}
```

**保留現有功能：**
- 多 endpoint 輪換（api1-api4.binance.com）
- 防頻率限制機制

---

### Module 2: Market Structure Analyzer（全新）

**職責：** 識別 SMC 市場結構要素

#### 2a: Structure Engine

```python
class StructureEngine:
    def find_swing_highs_lows(klines, n=3) -> list
    # 識別擺動高/低點（前後各 n 根 K 棒確認）

    def detect_bos(klines) -> list[BOS]
    # 識別 BOS（結構突破）
    # 返回：[{type: "bullish/bearish", bar_index, price, broke_high_index}]

    def detect_choch(klines) -> list[CHoCH]
    # 識別 CHoCH（性格轉換）
    # 返回：[{type, bar_index, price}]

    def get_bias(klines, lookback=50) -> str
    # 返回 "bullish" / "bearish" / "neutral"
```

#### 2b: Order Block Detector

```python
class OrderBlockDetector:
    def find_bullish_obs(klines) -> list[OrderBlock]
    # 識別所有有效的 Bullish OB
    # 條件：最後看空棒 + 後續位移 + BOS + 未緩解

    def find_bearish_obs(klines) -> list[OrderBlock]
    # 識別所有有效的 Bearish OB

    def is_mitigated(ob, current_price) -> bool
    # 判斷 OB 是否已被緩解

class OrderBlock:
    high: float
    low: float
    mid: float         # 50% 中點
    bar_index: int
    bias: str          # "bullish" / "bearish"
    is_valid: bool
    displacement_strength: float
    fvg_overlap: bool  # 是否有 FVG 重疊
    candle_count: int   # 🆕 OB 包含的 K 棒數（1-3）
    age_bars: int       # 🆕 距離當前的 K 棒數
```

### 🆕 2b-ext: Displacement 量化實作

> ⚠️ 回應 Review 指出的「位移強度沒有量化定義」問題。

```python
class DisplacementValidator:
    """驗證 OB 後方的位移是否有效"""

    # 配置參數
    config = {
        "min_total_move_atr": 1.5,    # 位移總幅度 ≥ 1.5×ATR
        "min_single_bar_atr": 0.8,    # 至少一根棒實體 ≥ 0.8×ATR
        "max_bars": 3,                 # 位移需在 3 根棒內完成
        "max_retrace_pct": 0.3,        # 位移中允許的最大回撤 ≤ 30%
    }

    def validate(self, klines, ob_end_index, bias, atr) -> DisplacementResult:
        """
        從 OB 結束位置往後看 max_bars 根 K 棒，驗證位移有效性

        Args:
            klines: K 棒數據
            ob_end_index: OB 最後一根棒的 index
            bias: "bullish" / "bearish"
            atr: ATR(14) 當前值

        Returns:
            DisplacementResult（含 is_valid, strength_score, has_fvg）
        """
        displacement_bars = klines[ob_end_index+1 : ob_end_index+1+self.config["max_bars"]]

        # 計算總位移
        if bias == "bullish":
            total_move = max(b.high for b in displacement_bars) - klines[ob_end_index].close
        else:
            total_move = klines[ob_end_index].close - min(b.low for b in displacement_bars)

        # 檢查最大單棒
        max_body = max(abs(b.close - b.open) for b in displacement_bars)

        # 計算強度評分
        score = 0
        if total_move >= 2.0 * atr:
            score += 1
        if len(displacement_bars) == 1 or (len(displacement_bars) <= 2 and max_body >= atr):
            score += 1  # 快速完成

        # 檢查 FVG
        has_fvg = self._check_fvg_in_displacement(displacement_bars, bias)
        if has_fvg:
            score += 1

        # 檢查 BOS
        caused_bos = self._check_bos(klines, ob_end_index, displacement_bars, bias)
        if caused_bos:
            score += 1  # 必要條件，但也計入評分

        is_valid = (
            total_move >= self.config["min_total_move_atr"] * atr
            and max_body >= self.config["min_single_bar_atr"] * atr
            and caused_bos  # 必要條件
        )

        return DisplacementResult(
            is_valid=is_valid,
            strength_score=score,  # 0-4，3+ 為強位移
            total_move=total_move,
            has_fvg=has_fvg,
            caused_bos=caused_bos
        )
```

#### 2c: FVG Detector

```python
class FVGDetector:
    def find_fvgs(klines, min_size_atr=0.5) -> list[FVG]
    # 識別所有 FVG（三棒組合）
    # 🆕 min_size_atr 從 0.3 調整為 0.5

    def is_filled(fvg, klines) -> bool
    # 判斷 FVG 是否已被填補

class FVG:
    upper: float
    lower: float
    mid: float
    bar_index: int
    bias: str     # "bullish" / "bearish"
    is_filled: bool
    atr_size: float
    mid_bar_body: float  # 🆕 中間棒實體大小（用於品質過濾）
```

#### 2d: Liquidity Mapper

```python
class LiquidityMapper:
    def find_equal_highs_lows(klines, tolerance=0.1) -> list
    # 識別等高/等低（Equal Highs/Lows）

    def find_swing_highs_lows(klines) -> list
    # 識別重要的 Swing 高低點

    def detect_liquidity_sweep(klines, lookback=10) -> LiquiditySweep | None
    # 偵測是否剛發生流動性掃除
    # 🆕 使用 Ch02 定義的量化判斷規則

class LiquiditySweep:
    type: str        # "buy_side" / "sell_side"
    swept_price: float
    bar_index: int
    reversal_strength: float
    grade: str       # 🆕 "A" / "B" / "C"（見 Ch02 掃除分級）
```

---

### Module 3: Signal Engine（全新）

**職責：** 根據 SMC 結構生成交易信號

```python
class SMCSignalEngine:

    def evaluate(
        data_htf: dict,     # 4H + 1H 數據
        data_ltf: dict,     # 5M 數據
        params: dict
    ) -> Signal | None:

        # Step 1: 確認 HTF 偏向
        bias = self.get_htf_bias(data_htf)
        if bias == "neutral":
            return None

        # Step 2: 找 HTF POI
        poi = self.find_active_poi(data_htf, bias)
        if not poi:
            return None

        # Step 3: 價格是否在 POI 附近？
        if not self.is_price_near_poi(current_price, poi):
            return None

        # Step 4: LTF 確認（流動性掃除 + CHoCH）
        ltf_confirmation = self.get_ltf_confirmation(data_ltf, bias)
        if not ltf_confirmation:
            return None

        # Step 5: 計算 SL/TP
        sl_tp = self.calculate_sl_tp(ltf_confirmation, bias)
        if sl_tp.rr < params["min_rr"]:
            return None
        # 🆕 手續費 R 檢查
        if sl_tp.fee_r > params["max_fee_r"]:
            return None

        # Step 6: 信號評分
        score = self.score_signal(bias, poi, ltf_confirmation, sl_tp)
        if score < params["min_score"]:
            return None

        return Signal(
            bias=bias,
            entry_price=current_price,
            sl=sl_tp.sl,
            tp1=sl_tp.tp1,
            tp2=sl_tp.tp2,
            score=score,
            rr=sl_tp.rr,
            fee_r=sl_tp.fee_r,  # 🆕
            poi=poi,
            confirmation=ltf_confirmation
        )
```

---

### Module 4: Trade Filter & Validator

**職責：** 最終過濾，確保所有交易符合風控要求

```python
class TradeValidator:
    def validate(signal: Signal, context: MarketContext) -> ValidationResult:
        checks = [
            self.check_adx(context),           # ADX > 20
            self.check_kill_zone(context),      # 在有效時段
            self.check_news_events(context),    # 無重大新聞
            self.check_daily_risk(context),     # 未超日損上限
            self.check_weekly_risk(context),    # 🆕 未超週損上限
            self.check_monthly_risk(context),   # 🆕 未超月回撤上限
            self.check_trade_count(context),    # 未超每日次數
            self.check_rr(signal),              # RR ≥ 1:2
            self.check_fee_r(signal),           # 🆕 手續費 R < 0.2
            self.check_sl_min(signal),          # 🆕 SL ≥ 1.5×ATR
            self.check_system_health(context),  # 🆕 滾動 PF > 0.8
        ]
        return ValidationResult(
            passed=all(c.passed for c in checks),
            failed_checks=[c for c in checks if not c.passed]
        )
```

---

### Module 5: Position Manager

**職責：** 管理進行中的交易（移動 SL、分批出場）

```python
class PositionManager:
    def on_bar(position: Position, current_bar: Bar) -> Action:
        # 每根 K 棒收盤時檢查（🆕 改為收盤價檢查）

        if self.is_tp1_hit(position, current_bar):
            return Action.PARTIAL_EXIT_50_PERCENT_MOVE_SL_TO_BEP

        if self.is_tp2_hit(position, current_bar):
            return Action.FULL_EXIT

        if self.is_sl_hit(position, current_bar):
            # 🆕 可選：盤中 SL vs 收盤價 SL 模式
            if self.sl_mode == "close":
                if current_bar.close_breaks_sl(position):
                    return Action.FULL_EXIT_LOSS
            else:
                return Action.FULL_EXIT_LOSS

        if self.should_trail_sl(position, current_bar):
            return Action.TRAIL_SL

        return Action.HOLD

    # 🆕 BEP 精確計算（含手續費）
    def calculate_bep(position: Position) -> float:
        fee_cost = position.entry_price * 0.0008  # 雙邊手續費
        if position.bias == "bullish":
            return position.entry_price + fee_cost
        else:
            return position.entry_price - fee_cost
```

---

## 7.3 🆕 多時框回測同步機制

> ⚠️ 回應 Review 指出的「缺少多時框同步」和「Look-ahead Bias」問題。

### 7.3.1 核心挑戰

新系統需要在 5M 逐棒回測時，同時存取 1H 和 4H 的結構資訊。關鍵問題是：**在回測的某個 5M K 棒時間點，4H K 棒可能尚未收盤。**

### 7.3.2 時間對齊方案

```python
class MultiTimeframeSync:
    """
    確保回測中不發生 Look-ahead Bias 的多時框資料同步器
    """

    def __init__(self, data_5m, data_1h, data_4h):
        self.data_5m = data_5m
        self.data_1h = data_1h
        self.data_4h = data_4h

    def get_available_htf_data(self, current_5m_bar) -> dict:
        """
        給定當前 5M K 棒的時間戳，返回此時「已完成收盤」的 HTF 資料。

        核心規則：
        - 只返回 close_time < current_5m_bar.open_time 的 HTF K 棒
        - 即：HTF 棒必須已完全收盤，才能在回測中使用
        - 正在進行中（尚未收盤）的 HTF 棒不可使用
        """
        current_time = current_5m_bar.open_time

        # 取得所有已完成的 1H K 棒
        available_1h = [
            bar for bar in self.data_1h
            if bar.close_time < current_time
        ]

        # 取得所有已完成的 4H K 棒
        available_4h = [
            bar for bar in self.data_4h
            if bar.close_time < current_time
        ]

        return {
            "1h": available_1h,
            "4h": available_4h,
            "1h_latest_close": available_1h[-1].close_time if available_1h else None,
            "4h_latest_close": available_4h[-1].close_time if available_4h else None,
        }
```

### 7.3.3 Look-ahead Bias 防護清單

```
回測中容易發生 Look-ahead Bias 的地方：

☐ HTF 偏向判斷
  ✅ 正確：只用已收盤的 4H K 棒判斷 BOS/CHoCH
  ❌ 錯誤：使用當前正在進行的 4H K 棒（它可能收盤時完全不同）

☐ HTF OB / FVG 識別
  ✅ 正確：OB/FVG 必須在已收盤的 HTF 棒上形成
  ❌ 錯誤：使用盤中 HTF 棒的高低點畫 OB

☐ ATR 計算
  ✅ 正確：ATR 使用截至前一根已收盤 K 棒的計算值
  ❌ 錯誤：ATR 包含當前尚未收盤的 K 棒

☐ 流動性池識別
  ✅ 正確：Swing High/Low 只使用已確認的（前後 N 根棒都收盤了）
  ❌ 錯誤：使用尚未確認的擺動點（可能被後續棒否定）

☐ 信號評分
  ✅ 正確：所有評分條件基於已完成的市場數據
  ❌ 錯誤：使用未來的價格變動來「確認」信號品質
```

### 7.3.4 回測引擎主迴圈

```python
class BacktestEngine:
    def run(self, data_5m, data_1h, data_4h, params):
        sync = MultiTimeframeSync(data_5m, data_1h, data_4h)

        # 🆕 Swing 確認延遲
        # Swing High/Low 需要前後各 N 根棒確認
        # 回測中：只有當 N 根後續棒都已收盤時，才標記該 Swing
        swing_confirm_bars = params["structure"]["swing_n"]

        for i, bar_5m in enumerate(data_5m):
            # 取得此刻可用的 HTF 資料（防止 Look-ahead）
            htf = sync.get_available_htf_data(bar_5m)

            # 分析 HTF 結構（只用已收盤資料）
            htf_analysis = self.analyzer.analyze(
                data_1h=htf["1h"],
                data_4h=htf["4h"],
            )

            # 分析 LTF 結構（只用截至 i-1 的 5M 資料）
            ltf_data = data_5m[:i]  # 不包含當前棒
            ltf_analysis = self.analyzer.analyze_ltf(ltf_data)

            # 管理現有持倉
            for pos in self.open_positions:
                action = self.position_manager.on_bar(pos, bar_5m)
                self.execute_action(action, pos, bar_5m)

            # 生成信號（基於已完成的分析）
            signal = self.signal_engine.evaluate(htf_analysis, ltf_analysis, params)

            # 過濾驗證
            if signal and self.validator.validate(signal, self.context).passed:
                self.open_position(signal, bar_5m)

        return self.calculate_results()
```

### 7.3.5 單元測試：Look-ahead Bias 驗證

```python
def test_no_lookahead_bias():
    """
    驗證回測中沒有使用未來資料。

    方法：
    在特定的 5M 時間點，檢查系統使用的 HTF 資料
    是否都在該時間點之前已完成收盤。
    """
    # 選擇一個 5M 時間點（例如 2026-01-15 16:25 UTC）
    test_time = datetime(2026, 1, 15, 16, 25)

    # 此時最新完成的 4H 棒應該是 12:00-16:00 UTC
    # 16:00-20:00 的 4H 棒尚未收盤，不可使用

    htf = sync.get_available_htf_data(bar_at_test_time)
    latest_4h = htf["4h"][-1]

    assert latest_4h.close_time <= test_time, \
        f"Look-ahead detected: using 4H bar closing at {latest_4h.close_time}"
```

---

## 7.4 資料流程圖

```
每根 5M K 棒收盤觸發：

1. Data Fetcher
   取得最新 5M/1H/4H 資料
   ↓
2. MultiTimeframeSync 🆕
   過濾出此時可用的 HTF 資料（防 Look-ahead）
   ↓
3. Market Structure Analyzer
   更新各時框的結構、OB、FVG、流動性圖
   ↓
4. Signal Engine
   HTF 偏向 → POI → LTF 確認 → SL/TP → 評分
   ↓ (有信號)
5. Trade Filter & Validator
   ADX + 時段 + 新聞 + 風控 + 系統健康度 → 通過/否決
   ↓ (通過)
6. Order Manager
   建立訂單、設置 SL/TP
   ↓ (已有持倉)
7. Position Manager
   檢查 TP1/TP2/SL，更新部分出場和移動 SL
```

---

## 7.5 參數設計

### 核心參數（新版 smc_params.json）

```json
{
  "structure": {
    "swing_n": 3,
    "swing_lookback": 50,
    "bos_require_close": true
  },
  "order_block": {
    "require_displacement": true,
    "require_bos_after": true,
    "max_ob_age_bars": 200,
    "max_consecutive_bars": 3,
    "fvg_overlap_bonus": true,
    "displacement": {
      "min_total_move_atr": 1.5,
      "min_single_bar_atr": 0.8,
      "max_bars": 3,
      "require_fvg": false
    }
  },
  "fvg": {
    "min_size_atr_mult": 0.5,
    "min_mid_bar_body_atr": 0.5,
    "entry_at_pct": 0.5
  },
  "liquidity": {
    "sweep_min_penetration_atr": 0.1,
    "sweep_max_penetration_atr": 1.5,
    "sweep_max_recovery_bars": 3,
    "equal_hl_tolerance_pct": 0.1
  },
  "signal": {
    "min_rr": 2.0,
    "min_score": 6,
    "max_fee_r": 0.2,
    "htf_timeframes": ["4h", "1h"],
    "ltf_timeframe": "5m"
  },
  "sl_tp": {
    "sl_method": "ob_low",
    "sl_buffer_atr_mult": 0.3,
    "sl_max_atr_mult": 2.5,
    "sl_min_atr_mult": 1.5,
    "sl_mode": "intrabar",
    "tp1_target": "nearest_liquidity",
    "tp2_target": "htf_liquidity",
    "tp1_exit_pct": 0.5,
    "bep_include_fees": true
  },
  "filter": {
    "adx_min": 20,
    "kill_zones": [
      {"start": "15:00", "end": "17:00"},
      {"start": "20:00", "end": "24:00"}
    ],
    "max_daily_trades": 5,
    "max_daily_loss_pct": 2.0,
    "max_weekly_loss_pct": 4.0,
    "max_monthly_drawdown_pct": 8.0,
    "monthly_drawdown_warning_pct": 5.0,
    "news_blackout_minutes": 30,
    "rolling_pf_window": 20,
    "rolling_pf_min": 0.8
  },
  "risk": {
    "risk_per_trade_pct": 1.0,
    "risk_model": "fixed",
    "kelly_cap_pct": 2.0,
    "grade_a_multiplier": 1.0,
    "grade_b_multiplier": 0.5,
    "drawdown_tiers": [
      {"drawdown_pct": 3.0, "risk_mult": 0.75},
      {"drawdown_pct": 5.0, "risk_mult": 0.5},
      {"drawdown_pct": 8.0, "risk_mult": 0.0}
    ]
  },
  "backtest": {
    "slippage_model": "atr_pct",
    "slippage_atr_pct": 0.05,
    "fee_rate": 0.0004,
    "htf_lookahead_protection": true
  }
}
```

---

## 7.6 🆕 滑點模型

> ⚠️ 回應 Review 指出的「缺少滑點模型」問題。

```python
class SlippageModel:
    """回測中的滑點模擬"""

    def __init__(self, model_type="atr_pct", params=None):
        self.model_type = model_type
        self.params = params or {}

    def apply(self, price, direction, atr):
        """
        Args:
            price: 理想成交價
            direction: "buy" / "sell"
            atr: 當前 ATR

        Returns:
            實際模擬成交價（含滑點）
        """
        if self.model_type == "fixed":
            # 固定點數滑點
            slip = self.params.get("points", 5)
        elif self.model_type == "atr_pct":
            # ATR 百分比滑點（更真實）
            slip = atr * self.params.get("pct", 0.05)
        else:
            slip = 0

        if direction == "buy":
            return price + slip  # 買入：成交價更高
        else:
            return price - slip  # 賣出：成交價更低

# 使用範例
slippage = SlippageModel("atr_pct", {"pct": 0.05})
# ATR = $200, 滑點 = $200 × 5% = $10
# 買入 $83,000 → 實際 $83,010
# 賣出 $83,000 → 實際 $82,990
```

**滑點參數建議：**

| 情境 | 模型 | 參數 | 預估滑點 |
|------|------|------|---------|
| 保守 | atr_pct | 5% | $10 |
| 正常 | atr_pct | 10% | $20 |
| Kill Zone 高波動 | atr_pct | 15% | $30 |
| 限價單（OB 進場）| fixed | 0 | $0 |

---

## 7.7 技術堆疊建議

| 層級 | 建議技術 | 理由 |
|------|---------|------|
| 語言 | Python 3.10+ | 現有基礎，生態豐富 |
| 套件管理 | uv | 快速、可靠的 Python 套件管理 |
| 資料擷取 | Binance REST API + WebSocket | 現有實作，已解決 geo-block |
| 計算 | NumPy + Pandas | 高效 K 線操作 |
| 回測 | 自建 backtest_engine v2 | 基於現有框架改進 |
| 參數優化 | 現有 optimizer.py（修改評分）| 框架可沿用 |
| 視覺化 | TradingView Lightweight Charts | 現有 history_viewer.py |
| 執行 | Binance Futures API | 自動下單 |
| 監控 | Telegram Bot | 即時通知 |

---

**下一章：** [08 - 開發路線圖](08-roadmap.md)
