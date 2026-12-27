# FP&A Profitability Dashboard

Which spending moves with profit? A two-view Tableau dashboard covering two decades of public-company financials.

**[Live dashboard](https://public.tableau.com/views/Company_Performance_Dashboard/d1_PerformanceOverview)** · [Case study](https://tcampayne.github.io/projects/fpa-dashboard/)

![Drivers view: how advertising, R&D and long-term debt line up with sales and profit](images/dashboard_drivers.png)

## The answer

In the Tableau Drivers view, advertising had the highest R² with sales and R&D had the highest with profit among the three measures compared.

| R² with | Sales | Profit |
| --- | ---: | ---: |
| Advertising | **36%** | 30% |
| R&D | 24% | **39%** |
| Long-term debt | 6% | 5% |

Each value comes from a separate trend line across companies. The fits show associations and are sensitive to differences in company size. I would use them to decide which relationships to investigate further.

## What the dashboard does

- **Overview:** sales, ad spend, R&D, headcount and profit over time for a chosen industry, plus the top five companies by revenue each year.
- **Drivers:** trend lines for a chosen expense, high- and low-profit companies compared, results by location, and profit per employee.

![Overview: KPI tiles, top companies by revenue and profit over time](images/dashboard_overview.png)

## Data and preparation

- Annual public-company financials in USD millions, mainly fiscal years 2000–2023. The spreadsheet's original provider isn't documented.
- Missing values stay missing instead of being filled in.
- Very large companies are kept. They are real, but they pull hard on the trend lines.
- Calculated fields show values in millions, billions or trillions.
- "High profit" means net income above $10 million in a year. Every field is defined in the [data dictionary](docs/data_dictionary.pdf).

## Limitations

- No controls for company size, industry or time.
- The overview tiles follow the industry filter, but the top-companies table covers every industry.
- Location totals reach the trillions, which suggests values summed across years. I draw no conclusions from that view.
- Preparation was done in Excel and Tableau, so refreshing the data is manual.

## Built with

Tableau (calculated fields, LOD expressions, parameters, sets, trend lines) and Excel.
