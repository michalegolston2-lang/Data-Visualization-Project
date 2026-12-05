LLM Interaction Log (Path A)
Michale Golston  
ITS 46600 – Data Visualization  
Summit & Stream Outfitters Interactive Sales Dashboard  

| # | Date | LLM and Version | Goal | Result | What I Checked, Fixed, or Changed |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 2026-11-30 | Gemini (2026) | Understand undergraduate requirements and choose between Path A and Path B (Section 3) | Worked immediately | Verified that undergrads can choose Path A with an 8-entry LLM log and reflection; confirmed required slicers, 5 chart types, master table, and deliverables. |
| 2 | 2026-11-30 | Gemini (2026) | Set up local Python virtual environment and run starter kit on Windows (Section 6.1) | Worked after 2 fixes | Fixed PowerShell `UnauthorizedAccess` ExecutionPolicy (`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`) and navigated into the nested `dashboard_starter_kit` folder before activating `.venv`. |
| 3 | 2026-11-30 | Gemini (2026) | Launch Streamlit app from Windows Command Prompt (`cmd.exe`) | Worked after 1 fix | Switched from `.ps1` activation script to `.venv\Scripts\activate.bat` and bypassed the one-time Streamlit email prompt to load `localhost:8501`. |
| 4 | 2026-11-30 | Gemini (2026) | Add the 5th sidebar slicer (`Customer segment`) and update `reset_filters()` (R1) | Worked immediately | Added `slicer("Customer segment", customers["Segment"], "f_segment")` and appended `"f_segment"` to the `reset_filters()` loop; tested clicking Reset filters to confirm all 5 slicers restore defaults. |
| 5 | 2026-11-30 | Gemini (2026) | Fix title/legend overlap and add sorted subcategory profit margin bar chart (`fig_bar`, G4) | Worked immediately | Increased top margin in `style()` from `t=60` to `t=85` so legends clear titles; verified `fig_bar` computes margin from filtered `df`, sorts ascending, and draws the dashed overall margin line. |
| 6 | 2026-11-30 | Gemini (2026) | Add USA per-capita choropleth map (`fig_map`, G5) and customer scatterplot (`fig_scatter`, G6) | Worked immediately | Checked that `fig_map` aggregates filtered `df` by state abbreviation and divides by `Population_2023_M * 1000` for rates; added `cust.empty` guard and slicer-scope caption under `fig_scatter` (R10). |
| 7 | 2026-11-30 | Gemini (2026) | Arrange new charts in a 2x2 grid under the Overview tab and populate the Customers tab (R7) | Worked immediately | Placed `fig_bar` and `fig_map` in a second `st.columns(2)` row under `tab_overview` and replaced the `TODO` alert in `tab_customers`; tested filtering by single regions and empty selections. |
| 8 | 2026-12-05 | Gemini (2026) | Clean up `app.py` header docstring and configure GitHub repository (`Data-Visualization-Project`, Section 10.1) | Worked after 1 fix | Replaced starter-kit TODO comments with final project documentation citing Section 8 snippets; created `.gitignore` via GitHub's web editor since the web uploader blocks hidden dotfiles. |

---

## Reflection (Section 7 of PDF Report)

Using an LLM as a coding assistant saved significant time on environment troubleshooting and layout boilerplate, allowing me to focus on verifying data accuracy and visual design. Specifically, when setting up the local environment on Windows, the LLM quickly diagnosed both the PowerShell script execution policy restriction and the difference between PowerShell (`.ps1`) and Command Prompt (`.bat`) activation scripts, which prevented stalled setup time. It also streamlined integrating the remaining three visualizations—the sorted subcategory margin bar chart, the USA per-capita choropleth map, and the log-scale customer scatterplot—into the existing starter kit structure without breaking variable names or styling helpers.

However, building an interactive dashboard highlighted why LLM outputs cannot be accepted blindly compared to static charts. In a static script, a chart only runs once against a fixed table; in Streamlit, every widget interaction re-runs the script from top to bottom, making slicer scope and empty-state handling critical. I had to verify that `fig_bar` and `fig_map` aggregated from the filtered `df` rather than the raw `tx` sheet, while `fig_scatter` filtered `customers` using only `Region` and `Segment` with an explicit caption explaining why `Category` and `Channel` do not apply. I also added an empty-selection check (`if cust.empty:`) so unchecking all customer segments displays a warning instead of crashing. Next time, I would install the Git CLI locally before starting so I can commit incrementally from VS Code rather than uploading files through the browser interface.
