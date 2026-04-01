# SMC Scalping Research

> 自動剝頭皮交易系統完整研究報告
> 基於 Smart Money Concepts (SMC) 方法論

## 研究版本

### research/ — v1 初版研究 (2026-03-31)

基礎研究報告，涵蓋 SMC 策略概述、核心概念、信號識別、回測發現與系統架構設計。

| 文件 | 說明 |
|------|------|
| [01-overview.md](research/01-overview.md) | 策略概述與研究目標 |
| [02-smc-fundamentals.md](research/02-smc-fundamentals.md) | SMC 核心概念詳解 |
| [03-signal-identification.md](research/03-signal-identification.md) | 信號識別系統 |
| [04-sl-tp-methodology.md](research/04-sl-tp-methodology.md) | SL/TP 設置方法論 |
| [05-trade-filters.md](research/05-trade-filters.md) | 交易過濾條件 |
| [06-backtest-findings.md](research/06-backtest-findings.md) | 回測研究發現與教訓 |
| [07-system-architecture.md](research/07-system-architecture.md) | 新系統架構設計 |
| [08-roadmap.md](research/08-roadmap.md) | 開發路線圖 |
| [09-review-opus.md](research/09-review-opus.md) | Claude Opus 審閱紀錄 |

### research02/ — v2 改進版研究 (2026-04-02)

根據 v1 審閱結果全面改進，新增演算法規格、PoC 驗證計劃、防前瞻偏差框架等關鍵文件。主要改進包括：將主觀 SMC 判斷轉化為精確演算法定義、強化多時框同步機制、新增統計驗證流程。

| 文件 | 說明 |
|------|------|
| [01-overview.md](research02/01-overview.md) | 策略概述與研究目標（更新版） |
| [02-smc-fundamentals.md](research02/02-smc-fundamentals.md) | SMC 核心概念詳解（含量化定義） |
| [03-signal-identification.md](research02/03-signal-identification.md) | 多時框信號工作流與 10 分評分系統 |
| [04-sl-tp-methodology.md](research02/04-sl-tp-methodology.md) | 結構式 SL/TP、Kelly Criterion 倉位管理 |
| [05-trade-filters.md](research02/05-trade-filters.md) | 六層過濾系統與動態風控 |
| [06-backtest-findings.md](research02/06-backtest-findings.md) | 90 天回測分析與組件分類（保留/修改/重建） |
| [07-system-architecture.md](research02/07-system-architecture.md) | 模組化架構設計與滑點建模 |
| [08-roadmap.md](research02/08-roadmap.md) | 五階段開發路線圖與成功指標 |
| [09-review-opus.md](research02/09-review-opus.md) | Claude Opus 4.6 審閱：37 項改進建議追蹤 |
| [10-algorithm-spec.md](research02/10-algorithm-spec.md) | **新增** 演算法規格：Swing 偵測、BOS/CHoCH、OB/FVG 量化 |
| [11-poc-validation.md](research02/11-poc-validation.md) | **新增** PoC 驗證計劃：200+ 手動標記與二項式檢定 |
| [12-lookahead-protection.md](research02/12-lookahead-protection.md) | **新增** 防前瞻偏差框架：7 項控制機制與自動測試 |

## 快速摘要

本研究旨在設計一套以 SMC 為核心的自動剝頭皮交易系統，目標商品為 **BTCUSDT 5m**。

核心設計原則：

- **多時框過濾**：4H/1H 定方向，5M 找進場
- **三層確認**：流動性掃除 + Order Block + FVG 疊加
- **動態 SL/TP**：以 SMC 結構設置，ATR 作為上限保護
- **強信號優先**：只在最高品質設置進場，寧可不做
- **PoC 先行**：統計驗證後才投入開發（v2 新增）
- **防前瞻偏差**：7 項回測完整性控制（v2 新增）

## v1 → v2 主要變更

1. 將主觀 SMC 判斷轉化為可量化的演算法定義（Swing n±3、OB 1-3 根 K 線規則）
2. 新增 Phase 0 PoC 驗證流程（200+ 手動標記 + 二項式檢定）
3. 建立 7 項防前瞻偏差控制機制與自動化測試套件
4. 強化多時框同步（MultiTimeframeSync）防止回測數據洩漏
5. 引入 Kelly Criterion 倉位管理與費用敏感度分析
6. 完善 Go/No-Go 決策閘門與備案策略

---

*研究日期：2026-03-31 (v1) / 2026-04-02 (v2)*
*研究者：Lewis*
