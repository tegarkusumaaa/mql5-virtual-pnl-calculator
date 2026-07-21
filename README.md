# MQL5 Interactive Virtual PnL & BEP Calculator
<img width="959" height="413" alt="image" src="https://github.com/user-attachments/assets/34789ef5-7091-45f0-b55d-70f18da11281" />
An interactive MetaTrader 5 (MT5) utility designed to dynamically project floating PnL, ROI, and calculate precise volume-weighted Break Even Points (BEP) using interactive visual elements directly on the chart.

## 🚀 Key Features
- **Interactive Drag-and-Drop HUD:** Drag the "Magic Line" on the chart to project floating PnL and ROI in real-time (`CHARTEVENT_OBJECT_DRAG`).
- **High-Precision Accounting Engine:** Automatically calculates volume-weighted Break Even Points (BEP) while integrating live swap rates and historical deal commissions for exact floating accuracy.
- **Bi-Directional Hedging Support:** Independently tracks BUY and SELL matrix calculations with dual dynamic Heads-Up Display (HUD) lines.
- **Low-Latency Architecture:** Built with asynchronous 100ms timer cycles and execution debouncing (throttling) to prevent chart lag and ensure low CPU overhead during rapid line adjustments.

## ⚙️ Input Parameters
- `InpHedgeMode`: Enable/disable bi-directional dual-line hedging mode.
- `InpMainLineColor` & `InpSecondLineColorSell`: Custom visual vectors for BUY and SELL channels.
- `InpBEPLineColor`: Vector color for average entry/BEP visualization.
- `InpTextPosition`: Dynamic HUD anchor positioning (Left/Right chart margins).

## 🛠️ Installation & Usage
1. Download `RiskManagementLine.mq5` from this repository.
2. Open MetaTrader 5, go to **File** > **Open Data Folder**.
3. Navigate to `MQL5` > `Experts` and paste the file inside.
4. Open MetaEditor (`F4`), compile `RiskManagementLine.mq5`, and attach it to any active MT5 chart.
