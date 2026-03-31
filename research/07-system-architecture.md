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
```

#### 2c: FVG Detector

```python
class FVGDetector:
    def find_fvgs(klines, min_size_atr=0.5) -> list[FVG]
    # 識別所有 FVG（三棒組合）
    # min_size_atr：FVG 最小尺寸（ATR 倍數），過濾太小的 FVG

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
    # 判斷邏輯：影線突破前高/低 + K 棒實體在前高/低之內

class LiquiditySweep:
    type: str        # "buy_side" / "sell_side"
    swept_price: float
    bar_index: int
    reversal_strength: float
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
            self.check_trade_count(context),    # 未超每日次數
            self.check_rr(signal),              # RR ≥ 1:2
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
        # 每根 K 棒檢查

        if self.is_tp1_hit(position, current_bar):
            return Action.PARTIAL_EXIT_50_PERCENT_MOVE_SL_TO_BEP

        if self.is_tp2_hit(position, current_bar):
            return Action.FULL_EXIT

        if self.is_sl_hit(position, current_bar):
            return Action.FULL_EXIT_LOSS

        if self.should_trail_sl(position, current_bar):
            return Action.TRAIL_SL

        return Action.HOLD
```

---

## 7.3 資料流程圖

```
每根 5M K 棒收盤觸發：

1. Data Fetcher
   取得最新 5M/1H/4H 資料
   ↓
2. Market Structure Analyzer
   更新各時框的結構、OB、FVG、流動性圖
   ↓
3. Signal Engine
   HTF 偏向 → POI → LTF 確認 → SL/TP → 評分
   ↓ (有信號)
4. Trade Filter & Validator
   ADX + 時段 + 新聞 + 風控 → 通過/否決
   ↓ (通過)
5. Order Manager
   建立訂單、設置 SL/TP
   ↓ (已有持倉)
6. Position Manager
   檢查 TP1/TP2/SL，更新部分出場和移動 SL
```

---

## 7.4 參數設計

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
    "fvg_overlap_bonus": true
  },
  "fvg": {
    "min_size_atr_mult": 0.3,
    "entry_at_pct": 0.5
  },
  "signal": {
    "min_rr": 2.0,
    "min_score": 6,
    "htf_timeframes": ["4h", "1h"],
    "ltf_timeframe": "5m"
  },
  "sl_tp": {
    "sl_method": "ob_low",
    "sl_buffer_points": 5,
    "sl_max_atr_mult": 2.5,
    "tp1_target": "nearest_liquidity",
    "tp2_target": "htf_liquidity",
    "tp1_exit_pct": 0.5
  },
  "filter": {
    "adx_min": 20,
    "kill_zones": [
      {"start": "15:00", "end": "17:00"},
      {"start": "20:00", "end": "24:00"}
    ],
    "max_daily_trades": 5,
    "max_daily_loss_pct": 2.0,
    "news_blackout_minutes": 30
  },
  "risk": {
    "risk_per_trade_pct": 1.0,
    "grade_a_multiplier": 1.0,
    "grade_b_multiplier": 0.5
  }
}
```

---

## 7.5 技術堆疊建議

| 層級 | 建議技術 | 理由 |
|------|---------|------|
| 語言 | Python 3.10+ | 現有基礎，生態豐富 |
| 資料擷取 | Binance REST API + WebSocket | 現有實作，已解決 geo-block |
| 計算 | NumPy + Pandas | 高效 K 線操作 |
| 回測 | 自建 backtest_engine v2 | 基於現有框架改進 |
| 參數優化 | 現有 optimizer.py（修改評分）| 框架可沿用 |
| 視覺化 | TradingView Lightweight Charts | 現有 history_viewer.py |
| 執行 | Binance Futures API | 自動下單 |
| 監控 | Telegram Bot | 即時通知 |

---

**下一章：** [08 - 開發路線圖](08-roadmap.md)
