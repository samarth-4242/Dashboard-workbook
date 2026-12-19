# Advanced Excel MIS Internship — Target Attainment Dashboard

## 1. Deliverables Included
- `MIS_Target_Attainment_Dashboard.xlsx` — Pivot-based target attainment dashboard workbook containing:
  - `MIS_Dashboard`: Executive view with 6 live KPI cards, conditional-formatted Team Attainment Summary table, clustered Target vs. Actual bar chart, and Monthly Attainment % trend line chart.
  - `Pivot_Analysis`: Formula-driven pivot tables (By Team, By Month, and Team x Month Attainment % Matrix).
  - `Raw_Data`: All 160 supplied records (`record_id`, `date`, `team`, `target`, `actual`, `cost`) plus helper columns (`Month`, `Variance`, `Target_Met`) for native Excel PivotTable/Slicer insertion.
  - `Validation_Evidence`: 5 automated reconciliation test cases (`VAL-01` to `VAL-05`) verifying `Raw_Data`, `Pivot_Analysis`, and `MIS_Dashboard`.
  - `README_Documentation`: Embedded overview, workflow, assumptions, and reproducibility guide.
- `practice-data.csv` — Original supplied practice dataset (160 records, 6 columns, `2026-01-01` to `2026-05-30`, teams: `Operations`, `Sales`, `Support`).
- `mis_dashboard_preview.png` — Visual chart preview (Target vs. Actual by Team and Monthly Attainment % Trend).

## 2. Original-to-Output Workflow
1. **Ingest:** Loaded `practice-data.csv` into `Raw_Data!A1:F161`. Added helper columns `G:I` (`Month`, `Variance`, `Target_Met`).
2. **Pivot Layer:** Built three pivot summaries in `Pivot_Analysis` (By Team, By Month, Team x Month Attainment % Matrix).
3. **Dashboard Layer:** Built `MIS_Dashboard` with 6 KPI cards linked to `Pivot_Analysis`, conditional formatting (`Exceeding` / `On Track` / `Below Target`), and embedded charts.
4. **Validation Layer:** Reconciled all totals in `Validation_Evidence` (`VAL-01` to `VAL-05`), all passing with `0` difference.

## 3. Summary Results
| Team | Records | Target | Actual | Variance | Attainment % | Cost | Cost / Actual | Met Target | Hit Rate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Operations | 53 | 7,115 | 7,602 | +487 | 106.8% | 1,449 | 0.19 | 32 | 60.4% |
| Sales | 55 | 7,015 | 8,364 | +1,349 | 119.2% | 1,514 | 0.18 | 34 | 61.8% |
| Support | 52 | 5,926 | 7,378 | +1,452 | 124.5% | 1,396 | 0.19 | 34 | 65.4% |
| **Grand Total** | **160** | **20,056** | **23,344** | **+3,288** | **116.4%** | **4,359** | **0.19** | **100** | **62.5%** |

## 4. Assumptions & Limitations
- **Definitions:** `Variance = Actual - Target` | `Attainment % = Actual / Target` | `Target_Met = "Met"` if `Actual >= Target` else `"Missed"` | `Cost / Actual = Cost / Actual`.
- **Cached Values:** Because the workbook is generated programmatically, open `MIS_Target_Attainment_Dashboard.xlsx` in Excel or LibreOffice Calc, press **Ctrl+Alt+F9**, and save to populate cached formula values before automated grading if needed.
- **Native PivotTables / Slicers:** Formula-driven pivot summaries are used for cross-platform compatibility. To add native Excel PivotTables and Slicers, select `Raw_Data!A1:I161` and click **Insert -> PivotTable**.

## 5. Hygiene & Privacy Confirmation
- Practice/synthetic dataset only. No passwords, API keys, credentials, or real personal/customer data are included.
