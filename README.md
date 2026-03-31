# SMC Scalping Research

> 自動剝頭皮交易系統完整研究報告
> 基於 Smart Money Concepts (SMC) 方法論

## 文件列表

| 文件 | 說明 |
|------|------|
| [research/01-overview.md](research/01-overview.md) | 策略概述與研究目標 |
| [research/02-smc-fundamentals.md](research/02-smc-fundamentals.md) | SMC 核心概念詳解 |
| [research/03-signal-identification.md](research/03-signal-identification.md) | 信號識別系統 |
| [research/04-sl-tp-methodology.md](research/04-sl-tp-methodology.md) | SL/TP 設置方法論 |
| [research/05-trade-filters.md](research/05-trade-filters.md) | 交易過濾條件 |
| [research/06-backtest-findings.md](research/06-backtest-findings.md) | 回測研究發現與教訓 |
| [research/07-system-architecture.md](research/07-system-architecture.md) | 新系統架構設計 |
| [research/08-roadmap.md](research/08-roadmap.md) | 開發路線圖 |

## 快速摘要

本研究旨在設計一套以 SMC 為核心的自動剝頭皮交易系統，目標商品為 **BTCUSDT 5m**。

核心設計原則：
- **多時框過濾**：4H/1H 定方向，5M 找進場
- **三層確認**：流動性掃除 + Order Block + FVG 疊加
- **動態 SL/TP**：以 SMC 結構設置，ATR 作為上限保護
- **強信號優先**：只在最高品質設置進場，寧可不做

---

*研究日期：2026-03-31*
*研究者：Lewis*
