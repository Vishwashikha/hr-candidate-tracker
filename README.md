# HR Candidate & Follow-up Tracker

A Microsoft Excel recruitment tracker built to manage job applicants, streamline follow-up schedules, and monitor hiring progress in real time.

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
- **Tool:** Microsoft Excel (`.xlsx`)
- **Formulas:** `COUNTIF`, `COUNTIFS`, `SUM`, `IF`, `TODAY()`
- **Features:** Data Validation (Dropdown Lists), Conditional Formatting, AutoFilter, Freeze Panes, Charts

## How to Use
1. Download `HR_Candidate_Tracker.xlsx` from this repository.
2. Open it in Microsoft Excel (or Google Sheets).
3. Update candidate statuses using the dropdown menu in Column F or add new rows—the **Dashboard** metrics and chart update automatically.
