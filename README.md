# Sales Performance Dashboard — Power BI

A single-page Power BI report putting sales performance in one place: sliceable by
time, geography, category, product and customer segment.

---

## Data model

A star schema with the measures kept in their own table:

| Table | Role |
|---|---|
| `Fact_System Order` | Order fact table |
| `Dim_Calendar` | Date dimension |
| `Key Measures` | Dedicated measures table — no measures scattered across fact tables |

Keeping measures in a separate table is a small thing that matters on a report
anyone else has to maintain: they are all in one place instead of hidden inside
whichever table they happened to be written against.

## DAX measures

| Measure |
|---|
| Total Sales |
| Total Orders |
| Total Customers |
| Total Quantity |
| Average Order Value |

## The page

Nine visuals on a single **Sales Performance Dashboard** page:

- Clustered bar chart
- Line chart
- Area chart
- Pie chart
- Funnel
- KPI card
- Two slicers
- Text box

Sliceable by **Category, City, Product, Segment and Year**.

## Using it

Open `sales-performance-dashboard.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
(free).

The sales data is sample/training data, not real business data.

## A note on the file

`.pbix` stores its data model as an XPress9-compressed VertiPaq stream, so the
underlying data cannot be read out of the file without Power BI itself. That is
why the portfolio site shows this project's structure and measures rather than
re-rendering its charts the way it does for the Excel project — the Excel
workbook's figures are readable, these are not.

---

Built by Saif Elgalaly. More work: <https://saifeleslamelgalaly.github.io/>
