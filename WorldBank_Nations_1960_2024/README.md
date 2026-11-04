# The countries of the world, 1960 to 2024

A seven-page Power BI report on eight World Bank development indicators for **216 countries and areas, every year from 1960 to 2024** (14,010 rows): population, GDP per person, GDP growth, unemployment, internet users, access to electricity, life expectancy and carbon dioxide per person. The people of these countries grew from 3.0 billion in 1960 to 8.0 billion in 2023, **their life expectancy (weighted by population) from 50.9 to 73.3 years and their GDP per person, in current dollars, from $513 to $13,423**.

The look is a sunrise: a cream page, **a pale orange header with the filters as dropdowns** (region, income band, decade and subregion), orange tabs and warm orange and blue in the charts, with a collapsible **Filters pane** on the right. Hovering over a bar, slice or point shows a small summary card (a tooltip page).

| Page | What it shows |
|---|---|
| Wealth | Five cards for the latest year (countries, population in 2024, GDP per person in 2023, life expectancy in 2023, internet users in 2023), GDP per person by region over time, population by region (stacked area), life expectancy by income band and GDP growth by decade |
| Rich and poor | **A bubble chart of life expectancy against GDP per person for every country, with a play axis from 1960 to 2024**, the number of countries in each income band by year and a table of the countries by GDP per person in 2023 |
| Connected | The share of people online by region since 1990, **the people online by region** (stacked area), the share online by income band in 2023 and the countries with the most people online |
| Power | Access to electricity by income band and **the people without electricity by region** since 2000, a table of the countries with the most people without electricity in 2022 and the same by region |
| Climate | Carbon dioxide per person by region, a bubble chart of carbon against GDP per person in 2022, unemployment by region and the richest and poorest country by decade |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **the world got longer-lived and richer, unevenly**. In 2023 life expectancy is 79.2 years in Europe, 78.7 in Northern America and 64.2 in Africa, and the share of people online is 93.6% in Northern America, 90.7% in Europe and 39.4% in Africa; **5.4 billion people are online** and China (1,278 million) and India (866 million) have the most. The people without electricity fell from 1,329 million in 2000 to 1,154 million in 2010 and 694 million in 2022, of whom 598 million live in Africa and 88 million in Nigeria, 80 million in the DR Congo and 56 million in Ethiopia. Carbon dioxide per person in 2022 is 14.5 tonnes in Northern America, 9.5 in Oceania, 7.2 in Europe, 4.8 in Asia, 2.6 in Latin America and 1.0 in Africa. Average GDP growth of the countries went from 5.4% in the 1960s to 3.0% in the 1990s and 2.3% in the 2020s so far. In 2023 the richest were Monaco ($256,800), Liechtenstein ($206,781) and Luxembourg ($133,231) and the poorest Burundi ($250), Afghanistan ($414) and the Central African Republic ($496).

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `Nations.pbip` from this folder (or `Nations.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 14,010 country-years), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

The World Bank, World Development Indicators (<https://databank.worldbank.org/source/world-development-indicators>), through the World Bank Indicators API: `NY.GDP.PCAP.CD`, `NY.GDP.MKTP.KD.ZG`, `SL.UEM.TOTL.ZS`, `IT.NET.USER.ZS`, `EG.ELC.ACCS.ZS`, `SP.DYN.LE00.IN`, `EN.GHG.CO2.PC.CE.AR5` and `SP.POP.TOTL`, data last updated on 8 October 2026, retrieved on 4 November 2026. The World Bank publishes the indicators under the Creative Commons Attribution 4.0 licence (CC BY 4.0), stated from its terms and not re-read when this report was made.
Preparation, stated on the About page: the eight indicators were joined by country and year, the World Bank's groups and regions (the world, income groups, regions and others) were left out, the UN's geographic regions were added by ISO code from the UN population file (so no further download was needed), and the decade and the income band added.
**Things to keep in mind.** The countries are those that the World Bank and the UN list share, so a few places such as the Channel Islands are missing. Many indicators begin late (the internet and electricity from 1990 and unemployment from 1991) and have gaps, so a chart of a group counts only the countries that have a value in that year; the electricity charts start in 2000 because the coverage before it is incomplete. Group figures are weighted by population (GDP growth is a plain average of the countries). The income bands use each year's GDP per person in current dollars, not adjusted for inflation, so a country moves between bands as prices change. The latest values can be estimates that the World Bank revises, and the unemployment figure is the ILO's modelled estimate.

## Measures

`Countries`, `Population (millions)`, `GDP per person ($)`, `Life expectancy (years)`, `Internet users (% of people)`, `Electricity access (% of people)`, `CO2 per person (tonnes)`, `Unemployment (%)`, `GDP growth (%)`, `People online (millions)`, `People without electricity (millions)`, `Richest country GDP per person`, `Poorest country GDP per person` and the four latest-year measures of the cards on the Wealth page are defined in the model and listed with their DAX on the About page; the number of rows is a count of country-years.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
