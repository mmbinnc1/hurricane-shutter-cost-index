# Hurricane Shutter Cost Index 2027: data files

What homeowners on the North and South Carolina coast have actually paid for hurricane shutters, from 18 years of installer invoices.

Published by [American Hurricane Shutters](https://www.ahscarolinas.com/), Wilmington, NC. Charts, analysis and the full write-up are in the [Hurricane Shutter Cost Index 2027](https://www.ahscarolinas.com/hurricane-shutter-cost-index/).

## Files

| File | What it holds |
|---|---|
| `data/price_per_sqft_by_year.csv` | Average invoiced price per square foot, installed, for four products by year, in actual dollars and October 2026 dollars |
| `data/rates_2027.csv` | 2027 published rates for ten products, in effect since December 19, 2026 |
| `data/cost_by_town.csv` | Median job size and cost for 19 towns, with the middle half of jobs (p25 to p75) |
| `data/cost_by_county.csv` | The same medians by county |
| `data/install_jobs_by_year.csv` | Install jobs per year, 2008 to November 2026 |
| `data/product_mix.csv` | Share of square footage for six products, all years and since 2022 |

## How the numbers were built

- **Source:** 5,827 invoice lines from American Hurricane Shutters accounting records, January 2008 to November 2026.
- **Job:** one or more invoices to the same customer within 90 days (1,612 jobs).
- **Town and county figures:** 1,382 residential jobs, re-priced at 2027 rates. They include $1,000 per motorized opening and leave out buildout on roll-downs and screens. Builder, HOA and commercial work is excluded.
- **Invoiced averages:** only years with at least five invoice lines for that product. Lines with obvious unit errors were excluded. Labor was billed separately before 2017 and has been added back.
- **Inflation:** Bureau of Labor Statistics CPI-U, converted to October 2026 dollars.

## Limits

- This is one company's data. Its customers lean toward higher-end coastal homes, so it describes that market, not every homeowner in the region.
- Re-pricing does not apply minimum sizes, so the smallest jobs read slightly low.
- Towns with fewer than 20 residential jobs appear only in their county total.
- All figures are aggregates. There are no customer names, addresses or single jobs.

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): free to use, including commercially, with credit.

> American Hurricane Shutters, "Hurricane Shutter Cost Index 2027," ahscarolinas.com, November 2026. https://www.ahscarolinas.com/hurricane-shutter-cost-index/
