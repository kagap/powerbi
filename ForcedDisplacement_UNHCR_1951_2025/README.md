# People forced to flee, 1951 to 2025

A seven-page Power BI report on the **population statistics of the UN refugee agency, UNHCR**: refugees, asylum seekers, people displaced inside their own country, other people in need of international protection, stateless people and the people who came back, **by country of origin, country of asylum and year, from 1951 to 2025** (138,816 rows).

The look is a passport: **a dark green cover as the page, cream pages as cards, the title in a red-framed stamp box** and the pages as small stamps (the open page is a red stamp), in a serif face. A collapsible Filters pane on the right filters by region of origin, region of asylum, decade, route, origin and asylum.

| Page | What it shows |
|---|---|
| Overview | Five cards for 2025 (people displaced, refugees, internally displaced, asylum seekers, returns), **people displaced by year as stacked areas** (refugees, asylum seekers, internally displaced and others), by region of origin, and a table of the countries people flee from |
| Origins | **A table of the countries of origin, 2025 against 2015**, the ten countries with the most people displaced in 2025 by year and a treemap |
| Hosts | A table of the countries of asylum, the share of each region of asylum by year and the countries that host the most people |
| Flows | **A matrix of the region of origin against the region of asylum**, a table of the biggest journeys from one country to another in 2025 and people abroad by year |
| Inside | Internally displaced people by year (counted from 1993), returns by year, stateless people by country of residence and internally displaced people by country in 2025 |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **forced displacement has about doubled in ten years**. By the rule of this report (refugees, asylum seekers, internally displaced people and other people in need of international protection) 108.9 million people are displaced in 2025, 113.3 million in 2024 and 56.8 million in 2015; in 2025 that is 28.5 million refugees, 9.0 million asylum seekers, 64.2 million internally displaced people and 7.2 million others, and 14.7 million returned (4.4 million refugees and 10.3 million internally displaced people). Sudan has the most people displaced (12.9 million, 9.1 million of them inside the country), then the Syrian Arab Republic (10.6 million), Ukraine (9.0 million), Venezuela (7.6 million), Colombia (7.5 million) and Afghanistan (7.2 million). The biggest journey is from Venezuela to Colombia (2.8 million), then from the Syrian Arab Republic to Turkiye (2.3 million). The count has also widened over time (internally displaced people from 1993, stateless people from 2004, other people in need of protection from 2018), so part of the rise is a wider count.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `Displaced.pbip` from this folder (or `Displaced.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 138,816 rows), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

UNHCR, Refugee Data Finder, the population statistics API (<https://api.unhcr.org/population/v1/population/>), all years 1951 to 2025 and all countries of origin and asylum, 84 requests, retrieved on 27 November 2026. UNHCR publishes the data for reuse with attribution under a Creative Commons licence (CC BY 4.0, stated from memory of its terms and not re-read when this report was made).
Preparation, stated on the About page: the numbers read as whole people, the UN regions added by ISO code, the decade, the route (across a border or inside the country) and the sum of people displaced added.
**Things to keep in mind.** People displaced is a rule of this report and not UNHCR's headline total (which counts more groups and other mandates: the Palestine refugees looked after by UNRWA are not in this data). The figures are stocks at the end of a year, not new arrivals. Internally displaced people, stateless people and returns of internally displaced people sit in the row where the country of origin and the country of asylum are the same. The origin Unknown holds people whose country of origin is not stated (1.47 million of the people in the United States in 2025). A few origins (Western Sahara, the Stateless, some territories) are shown as Other or unknown. Host communities and the others of concern are in the data but are not counted as displaced.

## Measures

`People displaced`, `Refugees abroad`, `Asylum seekers`, `Internally displaced`, `Other people in need of protection`, `Stateless people`, `Returns`, `People abroad`, `Origin countries`, `Asylum countries`, the 2025 and 2015 figures, `Change since 2015` and `People abroad in 2025` are defined, with their DAX, on the About page.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
