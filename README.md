# Afficionado Coffee Roasters: Time-of-Day Sales Dashboard

An interactive Excel dashboard that shows **when customers buy** at Afficionado Coffee Roasters, so staffing and opening hours can be planned on data rather than intuition.

- **Data:** 149,116 transactions, 3 stores (Astoria, Hell's Kitchen, Lower Manhattan), 9 product categories, $698,812 revenue, 214,470 items, 2025
- **Tool:** Excel workbook with formula-driven KPIs, charts and a heatmap (no macros, no external dependencies)

## Files

| File | What it is |
|---|---|
| `Afficionado_Dashboard.xlsx` | The interactive dashboard |
| `Afficionado_Research_Paper.docx` | Full method, charts, store-by-store analysis and recommendations |
| `Afficionado_Executive_Summary.docx` | One-page summary of findings and recommendations |

## Problem

The business wanted evidence on when its stores are busy: peak hours, differences between stores, and support for staffing and opening-hour decisions.

## How the dashboard works

Change the yellow control cells on the **Dashboard** sheet and everything updates:

- **Store:** All, or one store
- **Product category:** All, or one category
- **Time window:** preset, or a custom From / To hour
- **Chart metric:** Revenue, Quantity or Transactions

The dashboard has 8 KPI tiles, 7 charts, a store x time-bucket matrix and a store x hour heatmap.

### Workbook sheets

| Sheet | Purpose |
|---|---|
| `Dashboard` | Controls, KPIs, charts, matrix, heatmap |
| `Calc` | Formulas that respond to the controls |
| `Data_Agg` | Source data aggregated to store x hour x category (transactions, items, revenue) |
| `Data_Checks` | Reconciles the workbook to the source totals and records data-quality tests |
| `Notes` | Method and limitations |

## Key findings

- **Mornings drive the business.** 55.6% of revenue is earned between 06:00 and 11:59. The hours 08:00-10:59 account for 36% of transactions.
- **10:00 is the busiest hour at every store.** Volume falls by almost half at 11:00 and stays level through the afternoon.
- **Evenings are quiet.** Only 15% of revenue comes after 17:00.
- **Stores differ in rhythm, not size.** Revenue is about 33% per store. Astoria is steady all day (21% of revenue in the evening); Lower Manhattan is morning-focused and nearly idle after 19:00.
- **Product mix barely changes through the day.** Coffee and tea are about two-thirds of revenue in every period.

## Recommendations

1. Put the strongest staffing between 07:00 and 10:59 at all stores, stepping down at 11:00.
2. Use a steady, lower staffing level from midday to early evening.
3. Review the closing time at Lower Manhattan.
4. Keep evening cover at Astoria.
5. Record the transaction date in future data.

## Data quality

Checked on the source file: no missing values, no duplicate transaction IDs, no zero or negative quantities or prices, all timestamps valid. Workbook totals reconcile to the source (see `Data_Checks`).

## Limitations

- The data has **no calendar date**, only the year and time of day. Day-of-week, weekday vs weekend and weekly trends could not be assessed.
- Record order suggests the file may cover about 181 trading days (closer to six months than a full year). This is an inference and should be confirmed before seasonal planning.
- Three stores only; explanations such as commuter vs residential areas are hypotheses.

## Built with

Microsoft Excel: formulas, data validation dropdowns, charts and conditional-format heatmap.

## Author

Bhaumik Khona | [LinkedIn](https://www.linkedin.com/in/bhaumikkhona3110/)
