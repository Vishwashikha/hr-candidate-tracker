# HR Candidate & Follow-up Tracker

A Microsoft Excel recruitment tracker built to manage job applicants, streamline follow-up schedules, and monitor hiring progress in real time.

## Live Preview & Access
- **Download Excel File:** Click on `HR_Candidate_Tracker.xlsx` above and select **View raw** (or the download icon) to open the full workbook locally in Microsoft Excel.
  
## Project Overview
This spreadsheet simulates a real-world HR recruitment workflow using structured data entry, automated formulas, conditional formatting, and a visual summary dashboard.

## Sheets Included
1. **Candidate Tracker**
   - Tracks 30 sample candidate records across **Candidate ID, Candidate Name, Email, Job Position, Application Date, Application Status, Last Contacted, Next Follow-up,** and **Remarks**.
   - Uses **Data Validation dropdowns** for standardized status updates (*Applied, Shortlisted, Interview Scheduled, Selected, Rejected*).
   - Uses **Conditional Formatting** with `TODAY()` to highlight overdue follow-ups in red automatically.
   - Includes **AutoFilters** and **frozen headers** for quick sorting and candidate lookup.

2. **Dashboard**
   - Uses `COUNTIF` and `SUM` formulas to display total candidates, stage-wise counts, and stage percentages.
   - Uses `COUNTIFS` and `TODAY()` to track **Overdue**, **Due Today**, and **Upcoming** follow-ups.
   - Includes a dynamic **Column Chart** visualizing candidates across each recruitment stage.

## Tools & Excel Features Used
- **Tool:** Microsoft Excel (`.xlsx`) / Google Sheets
- **Formulas:** `COUNTIF`, `COUNTIFS`, `SUM`, `IF`, `TODAY()`
- **Features:** Data Validation (Dropdown Lists), Conditional Formatting, AutoFilter, Freeze Panes, Charts
