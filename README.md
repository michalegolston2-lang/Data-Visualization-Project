# Summit & Stream Outfitters – Interactive Sales Dashboard

**Author:** Michale Golston  
**Course:** ITS 46600 – Data Visualization  

## Overview & Target Audience
An interactive Streamlit and Plotly Express sales dashboard built for regional sales managers and leadership at **Summit & Stream Outfitters** to monitor company-wide performance, spot seasonal trends, evaluate product profitability, and identify high-potential customer segments across 30,000 transactions (2023–2025).

## Key Features
* **5 Multi-Select Sidebar Slicers + Reset:** Filter dynamically by `Year`, `Region`, `Category`, `Channel`, and `Customer segment`, with a single-click **Reset filters** button and graceful empty-selection handling.
* **5 Headline KPI Cards:** Real-time totals for **Revenue**, **Profit**, **Profit margin**, **Orders**, and **Return rate**.
* **Weekly Revenue Trend (`Overview` tab):** Resampled weekly sales line chart with shaded promotion and outage windows from the `Events` sheet.
* **Quarterly Category Mix (`Overview` tab):** Stacked column chart comparing quarterly revenue across all five product categories using an Okabe-Ito color-blind-safe palette.
* **Sorted Subcategory Profit Margin (`Overview` tab):** Horizontal bar chart sorted ascending by profit margin (formatted to 1 decimal place with dollar hover tooltips) and a vertical dashed benchmark line for overall average margin.
* **USA Per-Capita Choropleth Map (`Overview` tab):** Normalizes state revenue per 1,000 residents using the `State_Data` sheet so population size does not skew geographic comparisons.
* **Customer Income vs. Spend Scatterplot (`Customers` tab):** Log-scale scatterplot segmented by customer tier (`Casual`, `Enthusiast`, `Pro`) with explicit slicer-scope documentation.
* **Dynamic Summary & Master Table (`Data table` tab):** Interactive summary table grouped by `Category`, `Region`, `Subcategory`, or `Channel`, followed by the searchable 30,000-row transaction log with column selection and CSV export.

## How to Run Locally
1. **Clone or download the repository:**
   ```bash
   git clone https://github.com/michalegolston2-lang/Data-Visualization-Project.git
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # Windows Command Prompt:
   .venv\Scripts\activate.bat
   # macOS/Linux:
   source .venv/bin/activate
   ```

3. **Install dependencies and launch Streamlit:**
   ```bash
   pip install -r requirements.txt
   streamlit run app.py
   ```
The app opens at `http://localhost:8501`. Stop it with `Ctrl + C`.


## Files
- `app.py` - the dashboard (start here)
- `requirements.txt` - packages to install
- `data/DataViz_Midterm_Synthetic_Dataset.xlsx` - the dataset (do not edit)
  
## Known Limitations
- **Customer Scatterplot Slicer Scope:** The `Customers` sheet contains customer-level records without product or sales-channel columns; therefore, the scatterplot responds to `Region` and `Customer segment` slicers only, while `Year`, `Category`, and `Channel` do not filter it.
- **Static Synthetic Dataset:** All figures reflect the 2023–2025 course dataset (`DataViz_Midterm_Synthetic_Dataset.xlsx`) rather than a live database connection.
