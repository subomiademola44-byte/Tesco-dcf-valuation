# Tesco PLC – Discounted Cash Flow (DCF) Valuation

**Status:** Completed (November 2026)
**Tools:** Microsoft Excel / Google Sheets
**Question:** Is Tesco's share price (565p) higher or lower than the value of the cash the business will generate?

---

## Result

| Output | Value |
|---|---|
| Value per share (my model) | **551p** |
| Share price (5 Nov 2026) | 565p |
| Upside / (downside) | **(2.5%)** |
| Cost of equity | 8.3% |
| Terminal growth | 2.0% |
| Sensitivity range | ~430p to ~780p |

**Conclusion:** On my assumptions, Tesco is **fairly valued to slightly expensive**. It is a strong, cash-generative business with a growing market share, but the current share price already reflects most of that.

![Summary](screenshots/summary.png)

---

## Method

The workbook is built as a step-by-step model, one sheet per stage:

| Sheet | What it does |
|---|---|
| **Guide** | Purpose, colour key, method note and sources |
| **Inputs** | Every assumption in one place (blue cells) |
| **Historicals** | Five years of Tesco figures (FY21/22 – FY25/26) from its preliminary results |
| **Ratios** | Sales growth, operating margin, FCF margin, cash conversion, leverage, dividend payout |
| **Forecast** | Five-year projection of sales and free cash flow |
| **Discount Rate** | Cost of equity using CAPM |
| **DCF** | Discount factors, present values, terminal value, value per share |
| **Sensitivity** | 5×5 grid of value per share vs cost of equity and terminal growth |
| **Summary** | Key outputs, free cash flow chart and written conclusion |

### Key assumptions

| Assumption | Value | Reasoning |
|---|---|---|
| Sales growth | 3.5% a year | In line with recent like-for-like growth (FY25/26: 3.5%) |
| FCF margin | 3.0% | Below the 5-year average of 3.4% because the last two years were weaker (2.8%–2.9%) |
| Risk-free rate | 5.3% | UK 10-year gilt yield, late October 2026 |
| Beta | 0.6 | Middle of published estimates (0.56–0.61) |
| Equity risk premium | 5.0% | Common UK assumption |
| Terminal growth | 2.0% | Close to the UK long-run inflation target |

### Why cost of equity, not WACC

Tesco's reported free cash flow is **after** interest and lease payments, so it is cash available to shareholders only. It is therefore discounted at the **cost of equity**, and net debt is **not** subtracted at the end. Using WACC on after-interest cash flow (or subtracting debt twice) is a common DCF mistake.

---

## Sensitivity

About 75% of the value comes from the terminal value (beyond year 5), so the result depends heavily on the discount rate and long-term growth. Higher UK gilt yields alone reduced the value by about 50p per share.

![Sensitivity](screenshots/sensitivity.png)

Main risks: price competition from Aldi and Lidl, cost inflation (wages and energy), and interest rates staying high.

---

## Skills demonstrated

- Building a structured financial model from a blank workbook
- Relative, absolute (`$B$8`) and mixed (`$B5`, `C$4`) cell references
- Cross-sheet formulas, SUM, AVERAGE, and order of operations
- Ratio analysis and forecasting from historical data
- CAPM cost of equity and discounted cash flow valuation
- Sensitivity analysis and conditional formatting
- Industry colour-coding conventions (blue inputs, black formulas, green links)

---

## Files

| File | Description |
|---|---|
| `Tesco_DCF_Model.xlsx` | The full working model |
| `screenshots/` | Images of the Summary, DCF and Sensitivity sheets |

---

## Sources

- Tesco PLC Preliminary Results FY21/22, FY22/23, FY24/25 and FY25/26 – [tescoplc.com/investors](https://www.tescoplc.com/investors)
- Tesco PLC Total Voting Rights announcement, 31 July 2026 (shares in issue)
- Share price: Investing.com, close 5 November 2026
- UK 10-year gilt yield: Trading Economics, October 2026

*This is a personal learning project, not investment advice.*

---

**Author:** Subomi John Ademola
