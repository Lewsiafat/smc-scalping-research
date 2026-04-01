# SMC Scalping Research v2

> 自動剝頭皮交易系統完整研究報告
> 基於 Smart Money Concepts (SMC) 方法論
> **v2 修訂版** — 回應 Opus Review 所有建議

## 版本說明

v2 相較 v1 的主要變更：
- 🆕 **Phase 0 PoC 驗證**：在開發前先驗證 SMC 統計優勢
- 🆕 **演算法轉換規範**：所有 SMC 概念的精確數值定義
- 🆕 **Look-ahead Bias 防護**：完整的未來資料洩漏防護機制
- 🔧 **多層級風控**：日/週/月回撤上限 + 動態縮倉
- 🔧 **OB/FVG 定義修正**：多棒取法、位移量化、FVG 門檻調整
- 🔧 **手續費精確公式**：SL 距離敏感度分析
- 🔧 **Kelly Criterion**：科學的倉位管理模型

## 文件列表

| 文件 | 說明 | v2 變更 |
|------|------|---------|
| [01-overview.md](01-overview.md) | 策略概述與研究目標 | 🔧 新增 §1.4 自動化難度評估 |
| [02-smc-fundamentals.md](02-smc-fundamentals.md) | SMC 核心概念詳解 | 🔧 OB 多棒規則 + 位移量化 + FVG 門檻 |
| [03-signal-identification.md](03-signal-identification.md) | 信號識別系統 | 🔧 BTC 時段驗證 + PoC 步驟 |
| [04-sl-tp-methodology.md](04-sl-tp-methodology.md) | SL/TP 設置方法論 | 🔧 假突破處理 + Kelly + 手續費公式 |
| [05-trade-filters.md](05-trade-filters.md) | 交易過濾條件 | 🔧 多層級風控 + 動態縮倉 |
| [06-backtest-findings.md](06-backtest-findings.md) | 回測研究發現與教訓 | 🔧 保留/重建分類 |
| [07-system-architecture.md](07-system-architecture.md) | 新系統架構設計 | 🔧 多時框同步 + 位移量化 + 滑點模型 |
| [08-roadmap.md](08-roadmap.md) | 開發路線圖 | 🔧 新增 Phase 0 + Gate 決策點 |
| [09-review-opus.md](09-review-opus.md) | Opus Review 記錄 | 🔧 新增修正追蹤表 |
| [10-algorithm-spec.md](10-algorithm-spec.md) | 演算法轉換規範 | 🆕 全新章節 |
| [11-poc-validation.md](11-poc-validation.md) | PoC 驗證計畫 | 🆕 全新章節 |
| [12-lookahead-protection.md](12-lookahead-protection.md) | Look-ahead Bias 防護 | 🆕 全新章節 |

## 快速摘要

本研究旨在設計一套以 SMC 為核心的自動剝頭皮交易系統，目標商品為 **BTCUSDT 5m**。

核心設計原則：
- **PoC 先行**：開發前先驗證 SMC 的統計優勢（Phase 0）
- **多時框過濾**：4H/1H 定方向，5M 找進場
- **三層確認**：流動性掃除 + Order Block + FVG 疊加
- **動態 SL/TP**：以 SMC 結構設置，ATR 作為上限保護
- **強信號優先**：只在最高品質設置進場，寧可不做
- **多層風控**：日/週/月回撤管理 + 動態縮倉
- **Look-ahead 防護**：回測中嚴格防止未來資料洩漏

## 關鍵決策點

```
Gate 1（Phase 0 結束）：SMC 手動標記勝率 ≥ 50%？
  → Go：繼續 Phase 1
  → No-Go：中止，轉向其他策略

Gate 2（Phase 2 結束）：自動識別 vs 手動吻合度 ≥ 80%？
  → Go：繼續 Phase 3
  → No-Go：回退修正演算法
```

---

*研究日期：2026-03-31（v1）/ 2026-04-01（v2）*
*研究者：Lewis*
*Review：Claude Opus 4.6*
