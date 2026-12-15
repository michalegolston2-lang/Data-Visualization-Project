"""
Summit & Stream Outfitters - Interactive Sales Dashboard
ITS 46600 Course Project (Michale Golston)

Run: streamlit run app.py
Features: 5 sidebar slicers with reset, 5 KPI cards, weekly revenue trend with event bands,
quarterly category stacked column, sorted subcategory profit margin bar chart,
USA per-capita choropleth map, customer income vs. spend scatterplot, and exportable summary/master tables.
Adapted from the ITS 46600 starter kit and snippet library (Section 8).
"""
import pandas as pd
import plotly.express as px
import streamlit as st

st.set_page_config(page_title="Summit & Stream Dashboard", layout="wide")
st.title("Summit & Stream Outfitters - Sales Dashboard")
st.caption("Use the filters on the left. Every chart, KPI and the table update together.")

# ------------------------------------------------------------------ 1. DATA
from pathlib import Path

DATA_FILE = Path(__file__).parent / "data" / "DataViz_Midterm_Synthetic_Dataset.xlsx"

@st.cache_data                      # read the Excel file ONCE, not on every click
def load_data():
    sheets = pd.read_excel(
        DATA_FILE,
        sheet_name=["Transactions", "Customers", "State_Data", "Events"],
        dtype={"FIPS": str},        # keep the leading zero in state codes
    )
    return (sheets["Transactions"], sheets["Customers"],
            sheets["State_Data"], sheets["Events"])

tx, customers, states, events = load_data()

# ------------------------------------------------------------------ 2. SLICERS (sidebar)
st.sidebar.header("Filters")

def slicer(label, series, key):
    """Multi-select that starts with everything selected."""
    options = sorted(series.dropna().unique().tolist())
    return st.sidebar.multiselect(label, options, default=options, key=key)

years      = slicer("Year", tx["Year"], "f_year")
regions    = slicer("Region", tx["Region"], "f_region")
categories = slicer("Category", tx["Category"], "f_category")
channels   = slicer("Channel", tx["Channel"], "f_channel")
# Added 5th slicer for Customer Segment (filters the Customers sheet only)
segments   = slicer("Customer segment", customers["Segment"], "f_segment")


def reset_filters():
    # Added "f_segment" so clicking Reset filters clears all 5 slicers back to defaults
    for k in ("f_year", "f_region", "f_category", "f_channel", "f_segment"):
        st.session_state.pop(k, None)   # widgets fall back to their defaults

st.sidebar.button("Reset filters", on_click=reset_filters)

# ------------------------------------------------------------------ 3. FILTER
mask = (
    tx["Year"].isin(years)
    & tx["Region"].isin(regions)
    & tx["Category"].isin(categories)
    & tx["Channel"].isin(channels)
)
df = tx[mask]                       # every chart and the table use df

if df.empty:                        # handle "nothing selected" gracefully
    st.warning("No data for this combination of filters. Widen your selection.")
    st.stop()

# ------------------------------------------------------------------ 4. KPI CARDS
revenue = df["Revenue"].sum()
profit = df["Profit"].sum()
margin = profit / revenue if revenue else 0
orders = len(df)
return_rate = (df["Returned"] == "Yes").mean()

k1, k2, k3, k4, k5 = st.columns(5)
k1.metric("Revenue", f"${revenue:,.0f}")
k2.metric("Profit", f"${profit:,.0f}")
k3.metric("Profit margin", f"{margin:.1%}")
k4.metric("Orders", f"{orders:,}")
k5.metric("Return rate", f"{return_rate:.1%}")

# ------------------------------------------------------------------ 5. CHARTS
# colour-blind-safe palette (Okabe-Ito)
PALETTE = ["#0072B2", "#E69F00", "#009E73", "#CC79A7", "#56B4E9", "#D55E00"]

def style(fig, title):
    fig.update_layout(
        title=dict(text=title, x=0, font=dict(size=16)),
        template="simple_white", font=dict(size=13),
        # Increased top margin (t=85) so horizontal legends do not overlap chart titles
        margin=dict(l=10, r=10, t=85, b=10),
        legend=dict(orientation="h", y=1.12, title_text=""),
    )
    return fig


# weekly revenue is easier to read than 1,000+ noisy daily points
weekly = (df.set_index("Date")["Revenue"].resample("W").sum().reset_index())
fig_trend = px.line(weekly, x="Date", y="Revenue", color_discrete_sequence=[PALETTE[0]])
fig_trend.update_yaxes(title="Weekly revenue ($)", tickformat="$,.0f")
fig_trend.update_xaxes(title="")

# shade promotion / disruption windows from the Events sheet
ev = events.copy()
ev["Start"] = pd.to_datetime(ev["Start"])
ev["End"] = pd.to_datetime(ev["End"])
ev = ev[ev["Start"].dt.year.isin(years)]
for _, e in ev.iterrows():
    fig_trend.add_vrect(x0=e["Start"], x1=e["End"] + pd.Timedelta(days=1),
                        fillcolor="#999999", opacity=0.15, line_width=0)

style(fig_trend, "Weekly revenue (shaded = promotions / outage)")

df = df.assign(YearQuarter=df["Year"].astype(str) + "-" + df["Quarter"])
mix = df.groupby(["YearQuarter", "Category"], as_index=False)["Revenue"].sum()

fig_mix = px.bar(
    mix, x="YearQuarter", y="Revenue", color="Category", barmode="stack",
    category_orders={"Category": ["Apparel", "Footwear", "Equipment",
                                  "Accessories", "Nutrition"]},
    color_discrete_sequence=PALETTE,
)
fig_mix.update_yaxes(title="Revenue ($)", tickformat="$,.0f")
fig_mix.update_xaxes(title="")
style(fig_mix, "Quarterly revenue by category")


# 1. Sorted bar chart of profit margin by subcategory (G4)
# Group filtered transactions by Subcategory to calculate and sort profit margin (Goal G4)
sub = df.groupby("Subcategory").agg(Revenue=("Revenue", "sum"), Profit=("Profit", "sum"))
sub["Margin"] = sub["Profit"] / sub["Revenue"]
sub = sub.sort_values("Margin").reset_index()          # sorted, not alphabetical
overall = df["Profit"].sum() / df["Revenue"].sum() if df["Revenue"].sum() else 0

fig_bar = px.bar(
    sub, x="Margin", y="Subcategory", orientation="h",
    color_discrete_sequence=[PALETTE[0]],
    text=sub["Margin"].map("{:.1%}".format),
    hover_data={"Revenue": ":$,.0f", "Profit": ":$,.0f", "Margin": ":.1%"},
)
fig_bar.add_vline(x=overall, line_dash="dash", line_color="#444444")   # overall average
fig_bar.update_xaxes(title="Profit margin", tickformat=".1%", rangemode="tozero")


# 2. Choropleth map of revenue per 1,000 residents (G5)
# Aggregate filtered revenue by state and join State_Data for population (Goal G5)
by_state = (
    df.groupby("State", as_index=False)["Revenue"].sum()
      .rename(columns={"State": "Abbrev"})
      .merge(states[["Abbrev", "State", "Population_2023_M"]], on="Abbrev")
)
# Normalize revenue per 1,000 residents so large-population states do not skew totals
pop_k = by_state["Population_2023_M"] * 1000          # population in thousands
by_state["Revenue per 1,000 residents"] = by_state["Revenue"] / pop_k

fig_map = px.choropleth(
    by_state, locations="Abbrev", locationmode="USA-states", scope="usa",
    color="Revenue per 1,000 residents", hover_name="State",
    color_continuous_scale="Blues",
)
fig_map.update_layout(margin=dict(l=0, r=0, t=60, b=0))
style(fig_map, "Revenue per 1,000 residents (rates, not totals)")


# 3. Scatterplot from the Customers sheet (G6)
# Filter Customers sheet by Region and Segment only (no Category/Channel in this table, Goal G6)
cust = customers[customers["Region"].isin(regions) & customers["Segment"].isin(segments)]

if not cust.empty:
    fig_scatter = px.scatter(
        cust, x="Annual_Income_K", y="Total_Spend", color="Segment",
        opacity=0.45, log_x=True, log_y=True, color_discrete_sequence=PALETTE,
        hover_data=["CustomerID", "Orders"],
    )
    fig_scatter.update_xaxes(title="Annual income ($ thousands, log scale)")
    fig_scatter.update_yaxes(title="Total spend ($, log scale)")
    style(fig_scatter, "Income vs. lifetime spend by segment")
# ------------------------------------------------------------------ 6. LAYOUT
tab_overview, tab_customers, tab_data = st.tabs(["Overview", "Customers", "Data table"])

with tab_overview:
    left, right = st.columns(2)
    with left:
        st.plotly_chart(fig_trend, use_container_width=True)
    with right:
        st.plotly_chart(fig_mix, use_container_width=True)

    # Second row of 2-column grid for Subcategory Margin bar chart and USA Choropleth map
    row2_left, row2_right = st.columns(2)
    with row2_left:
        st.plotly_chart(fig_bar, use_container_width=True)
    with row2_right:
        st.plotly_chart(fig_map, use_container_width=True)

with tab_customers:
    # Show friendly warning on empty selection; otherwise display scatterplot + slicer-scope note
    if cust.empty:
        st.warning("No customer data matches the selected Region and Segment filters.")
    else:
        st.plotly_chart(fig_scatter, use_container_width=True)
        st.caption(
            "Note: this chart responds to Region and Segment only "
            "(the Customers table has no Category or Channel)."
        )

with tab_data:
    st.subheader("Summary Table")
    group_col = st.selectbox(
        "Summarize by",
        ["Category", "Region", "Subcategory", "Channel"],
        key="summary_group",
    )
    summary = (
        df.groupby(group_col, as_index=False)
        .agg(
            Orders=("Revenue", "count"),
            Revenue=("Revenue", "sum"),
            Profit=("Profit", "sum"),
            Returns=("Returned", lambda s: (s == "Yes").sum()),
        )
        .sort_values("Revenue", ascending=False)
    )
    summary["Profit Margin"] = summary["Profit"] / summary["Revenue"]
    summary["Return Rate"] = summary["Returns"] / summary["Orders"]

    st.dataframe(
        summary[[group_col, "Orders", "Revenue", "Profit", "Profit Margin", "Return Rate"]],
        hide_index=True,
        use_container_width=True,
        column_config={
            "Orders": st.column_config.NumberColumn(format="%d"),
            "Revenue": st.column_config.NumberColumn(format="$%,.0f"),
            "Profit": st.column_config.NumberColumn(format="$%,.0f"),
            "Profit Margin": st.column_config.NumberColumn(format="%.1%"),
            "Return Rate": st.column_config.NumberColumn(format="%.1%"),
        },
    )

    st.divider()
    st.subheader("All Filtered Transactions")
    all_cols = list(df.columns)
    shown = st.multiselect("Columns to show", all_cols, default=all_cols, key="f_cols")

    table = df[shown].sort_values("Date", ascending=False) if "Date" in shown else df[shown]
    st.write(f"{len(table):,} rows match the current filters")
    st.dataframe(table, hide_index=True)

    st.download_button(
        "Download filtered data (CSV)",
        data=table.to_csv(index=False).encode("utf-8"),
        file_name="filtered_transactions.csv",
        mime="text/csv",
    )

