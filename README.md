<a className="gh-badge" href="https://datahub.io/core/pharmaceutical-drug-spending"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Pharmaceutical drug spending by country from 1970 to 2025, with indicators such as share of total health spending, spending in USD per capita (using economy-wide PPPs), and share of GDP. Also includes total spending in millions of USD per country per year.

## Data

Data comes from Organisation for Economic Cooperation and Development on https://data.oecd.org/healthres/pharmaceutical-spending.htm

It consists of useful information about percent of health spending, percent of GDP and US dollars per capita for specific countries. Also, we added total spending by countries using their population data.

Population data comes from https://raw.githubusercontent.com/datasets/population/refs/heads/main/data/population.csv since it is regularly updated and includes all country codes.

## Preparation 

There are several steps have been done to get final data.

* We extracted separately each resource by "percent of health spending", "percent of GDP" and "US dollars per capita"
* We merged them into one resource and added new column "TOTAL_SPEND"

"TOTAL_SPEND" is calculated using "US dollars per capita" and "population" data (USD_CAP × population ÷ 1,000,000, rounded to 2 decimal places).
Source for original pharmacy drug spending: OECD System of Health Accounts (SHA) via `https://sdmx.oecd.org/public/rest/data/OECD.ELS.HD,DSD_SHA@DF_SHA,1.1/` (function HC51, pharmaceuticals and other medical non-durable goods).

Source change (November 2026): OECD retired the old `stats.oecd.org` PHARMAEXP indicator, so the data now comes from the System of Health Accounts, function HC51, which is the same definition. OECD revises past years, so earlier values can differ slightly from versions of this dataset built before November 2026.

Process is recorded and automated in python script:

```
# to get population.csv
python scripts/population.py 
# to get final data.csv
python scripts/process.py
```

## License

This dataset is licensed under the [Open Data Commons Public Domain Dedication and Licence (PDDL) v1.0](https://opendatacommons.org/licenses/pddl/) (`ODC-PDDL-1.0`).
