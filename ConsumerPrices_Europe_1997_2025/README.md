# Consumer prices in Europe, 1997 to 2025

A seven-page Power BI report on the **annual rate of consumer price inflation** (the harmonised index of consumer prices, HICP) for 37 European countries, the United States and the totals for the European Union and the euro area, **month by month from January 1997 to December 2025**, in 17 categories (all items, the 12 main groups of goods and services and four special groups: energy, food with alcohol and tobacco, services and the core). A row is one country, one category and one month: 211,598 rows.

The look is a till receipt: **warm paper, a monospace face, a dashed rule under a title in capitals and the pages numbered like items** (01 PRICES, 02 COUNTRIES...), black ink with a red total and a heat colour that runs from blue (falling prices) through white to red. The Filters pane on the right filters by group of countries, category, country and period.

| Page | What it shows |
|---|---|
| Prices | Five cards (countries, EU inflation in 2025 and in 2022, the highest rate in 2022, the share of country-months above 2%), overall inflation by month for the EU and five countries, by year for the EU, the median by group of countries and by period |
| Countries | **A heat table of every country by year** (red: prices rising fast, blue: falling) and a table of the countries with the rates of 2025, 2022 and the highest of all |
| Basket | The EU rate by month for all items, energy, food, services and the core, the average of the twelve main groups since 2000, **a heat table of the groups by year** and the rates of energy, services and food by period |
| Shock | The rate of 2022 by country, **2025 against 2022 in a scatter** (Turkiye is left off), the peak of 2022 in six countries and the highest rates in the data |
| Gaps | Energy against food in 2022 for each country, the share of months above 2%, the rate of 2025 by country and the lowest rates (falling prices) |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **the 2022 shock was an energy shock that turned into food and services**. For the EU as a whole all-items inflation peaked at 11.5% in October 2022 (the annual average of 2022 is 9.2%), energy prices peaked at 41.1% in June 2022, food with alcohol and tobacco at 16.9% in March 2023 and services at 6.3% in July 2023. By 2025 the EU rate is back at 2.5% on average, with energy near zero (-0.6% on average) and services at 3.8%. The 2022 rates ranged from 2.7% in Switzerland to 19.4% in Estonia (72.0% in Turkiye) and the three Baltic states were highest in the EU. These are readings of the data, not a model of why prices rose.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `PricesEurope.pbip` from this folder (or `PricesEurope.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 211,598 rows), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

Eurostat, HICP, annual rate of change (`prc_hicp_manr`), one request to the Eurostat dissemination API (SDMX-CSV, monthly, annual rate of change) for the 17 categories, retrieved on 6 November 2026; the data ends in December 2025. Eurostat publishes its data for reuse with attribution (stated from memory of its copyright notice and not re-read when this report was made).
Preparation, stated on the About page: the overlapping aggregates (EU, EU28, EEA, EA19, EA20) were left out, the country and category names written out (and shortened), and the group of countries, category type and period added.
**Things to keep in mind.** Some series start late (the EU total in December 2000, North Macedonia and Switzerland in December 2005, Serbia in 2006, Albania, Kosovo and Montenegro in 2016), the United Kingdom stops in November 2020 and the United States in December 2024. The first months of Bulgaria and Romania in 1997 are hyperinflation (548% for Bulgaria in December 1997). A chart of several countries or categories averages the rates of its rows with equal weight (the median where the title says so), so a group is not weighted by the size of its countries. The groups of countries are a rule of this report (the euro area members of 2025 are the 20 countries that had the euro at the end of the data; Bulgaria joined in January 2026). The category names are shortened.

## Measures

`Inflation rate (%)`, `Overall inflation (%)`, `Highest rate (%)`, `Countries`, `Inflation in 2025 (%)`, `Inflation in 2022 (%)`, `Share of months above 2%`, `EU inflation (%)`, `Food inflation in 2022 (%)`, `Energy inflation in 2022 (%)`, `Median overall inflation (%)`, `Lowest rate (%)`, the two colour measures, `EU inflation in 2025 (%)`, `EU inflation in 2022 (%)` and `Highest rate in 2022 (%)` are defined, with their DAX, on the About page.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
