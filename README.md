# NGO Budget Dashboard 2025

**Power BI · DAX · Budget monitoring**  
Abdi Ibrahim Isse | [Portfolio](https://abdi-ibrahim-isse.coolcharm32768.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/abdi-ibrahim-isse-0893572bb/)

How can an organisation spend 99.4% of its annual budget and still overspend on transport by $10,268?

I compared monthly budgets with actual spending across four programmes. The organisation spent **$539,360** against a **$542,400** budget, leaving **$3,040**. Savings in three categories masked the transport overrun.

![Power BI report showing monthly budget versus spending, programme totals and cost category variances](NGO_Dashboard.png)

[Explore the interactive programme chart](https://abdi-ibrahim-isse.coolcharm32768.chatgpt.site/) · [View the source data](Spending.csv)

## Where spending differed from plan

| Category | Budget | Actual | Balance |
| :--- | ---: | ---: | ---: |
| Transport | $110,400 | $120,668 | −$10,268 |
| Personnel | $211,200 | $204,376 | $6,824 |
| Supplies | $160,800 | $156,007 | $4,793 |
| Operations | $60,000 | $58,309 | $1,691 |
| **Total** | **$542,400** | **$539,360** | **$3,040** |

Water & sanitation was the only programme over budget, by $4,615. Programme and category totals describe the same spending from different angles, so their overruns should not be added together.

## How to reproduce the analysis

1. Import [Spending.csv](Spending.csv) into Power BI Desktop as a table named **Spending**. Set Month to Date and Budget and Actual to Whole Number.
2. Create each of these DAX measures separately.

~~~dax
Planned USD = SUM(Spending[Budget])

Spent USD = SUM(Spending[Actual])

Balance USD = [Planned USD] - [Spent USD]

Utilization = DIVIDE([Spent USD], [Planned USD])
~~~

3. Format the first three measures as USD and utilization as a percentage. Plot planned and actual spending by month in a clustered column chart.
4. Add programme and category slicers. Select Transport to check that utilization reaches 109.3%. Clear the filter to return to 99.4%.

## Data and limitations

All figures are simulated for a portfolio exercise. The 192 rows cover 12 months, four programmes and four cost categories, with one row per combination. No real NGO or donor records are included.

The data shows where overspending occurred. To determine whether transport costs rose because of more trips or higher costs per trip, I would compare trip logs with invoices.
