# Netflix Top 10: what the world watched, 2021 to 2026

A seven-page Power BI report on the weekly Netflix top 10 lists of 94 countries, July 2021 to December 2026: hits, films and series by country, titles not in English and a page for Poland.

The look is **a cinema front: the title in a light box with glowing bulbs, the pages as tickets, gold and red on a dark curtain**. The charts are native Power BI visuals; the header is one picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| On now | Five cards, the hours viewed by month, the most watched titles and the titles by region |
| Hits | Films by views, series by hours, **country-weeks against hours** and the most weeks at number 1 |
| Countries | Different titles by country, **the share of titles that charted nowhere else** and how far titles travel |
| Languages | The share of hours not in English by month and year, and the biggest such titles |
| Poland | The series and films with the most weeks in Poland's top 10, and the titles that charted only there |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **Most hits stay at home.** 37% of the 12,710 titles charted in one country only and 8% reached more than 60. In Japan 38% of the titles on the list were on no other country's list, in South Korea 27%, in Poland 6.8%. Titles not in English took 38% of the 200.5 billion hours on the global lists, about the same in 2025 as in 2021. *Stranger Things* leads by hours (5.8 billion, all seasons), *Squid Game* by country-weeks at number 1 (1,024) and *KPop Demon Hunters* is far ahead among films (693 million views, against 172 million for the second). In Poland the longest runner is *Kitty Kotty*: 195 weeks in the top 10 and on no other country's list.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `NetflixTop10.pbip` from this folder (or `NetflixTop10.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

Netflix Top 10 (https://www.netflix.com/tudum/top10), the files all-weeks-countries.tsv (34 MB) and all-weeks-global.tsv (0.9 MB), retrieved on 23 December 2026. The data belongs to Netflix; its terms were not re-read when this report was made. This report is not affiliated with Netflix. Prepared: the two files joined in one table, the region, language and reach of a title added.

**Things to keep in mind.** The weekly top 10 lists that Netflix publishes, from the week ending 4 July 2021 to the week ending 20 December 2026. There are two kinds of rows. The country lists hold the ten films and ten series of every country and week (94 countries, 532,660 rows; Russia stops in February 2022) with the rank only. The global list holds forty titles a week (11,440 rows) with the hours viewed, and since June 2023 also the views (hours divided by running time). So the hours and the views are worldwide figures of the titles on the global lists, not of the whole service, and they are empty when a country is chosen. A country-week is one place on one country's list in one week; a series with two seasons on the list at once counts twice. A title is matched by its name, so two different titles with the same name are counted as one. The language is known only in the global list (in English or not). Titles that charted nowhere else are titles that were on the list of one country only in the whole period. 2021 has only the second half of the year.

## Measures

`Hours viewed (billion)`, `Titles`, `Countries reached`, `Country-weeks in the top 10`, `Country-weeks at number 1`, `Share of hours not in English`, `Views (million)`, `Share of one-country titles`, `Weeks in the global top 10`, `Hours viewed (million)`, `Hours a week (million)` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
