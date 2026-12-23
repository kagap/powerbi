# The world's wars: deaths in organised violence, 1989 to 2025

A seven-page Power BI report on 4.26 million deaths in organised violence, 1989 to 2025, from the Uppsala Conflict Data Program: a map, countries, conflicts and civilians.

The look is **a staff map: contour lines in the margins and the pages as typed strips pinned to the left edge**. The charts are native Power BI visuals; the header is one picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Briefing | Five cards, deaths by year and kind of violence, by region, and the low, best and high estimate |
| Map | **A map of the deaths drawn as dots** of two degrees (no map service) |
| Countries | Countries since 1989 and in 2025, and region by decade |
| Conflicts | The deadliest conflicts, four wars by year and the number of conflicts by year |
| Civilians | Civilians killed by year, region and country, and attacks on civilians without Rwanda in 1994 |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **The 2020s are already deadlier than the whole of the 2010s**: 1.26 million deaths in six years against 0.97 million in ten. 2022 was the worst year since the genocide in Rwanda in 1994, mostly because of Ethiopia (165,000 deaths) and Ukraine (101,000). In 2025 the source counts 245,000 deaths (between 171,000 and 352,000), of them 90,000 in Ukraine and 75,000 in Sudan. At least 37% of all the dead since 1989 were civilians. The number of conflicts with deaths in a year went from 166 in 2010 to 302 in 2025. Only direct deaths are counted, not hunger or disease.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `WorldWars.pbip` from this folder (or `WorldWars.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

UCDP Georeferenced Event Dataset (GED) Global version 26.1, Uppsala Conflict Data Program (https://ucdp.uu.se/downloads), licence CC BY 4.0, retrieved on 23 December 2026. Cite: Davies, Pettersson and Öberg (2026), Organized violence 1989–2025, Journal of Peace Research; Sundberg and Melander (2013), Introducing the UCDP Georeferenced Event Dataset, Journal of Peace Research 50(4). Changed: events summed by month, conflict and square of two degrees.

**Things to keep in mind.** Deaths in organised violence recorded by the Uppsala Conflict Data Program: 417,968 events from 1989 to 2025. There are three kinds of violence: wars in which a state is a side, fights between armed groups without a state, and attacks on civilians by a state or a group. Only conflicts that reached 25 deaths in some year are in the data, and only direct deaths from the violence: hunger, disease and missing care, which in many wars kill more people, are not counted. The figures are the source's best estimate; the low and high estimates are on the first page. Events are found mostly through news and reports, so places with little reporting are undercounted, and the newest year is usually corrected later. The civilians are those that the source could identify as civilians, a lower limit. The genocide in Rwanda in 1994, with over 770,000 deaths in the data, towers over everything else on some charts. A dot on the map is a square of two degrees, not a place.

## Measures

`Deaths`, `Deaths in 2025`, `Civilians killed`, `Countries with deaths`, `Conflicts`, `Events`, `Low estimate`, `High estimate`, `Latitude`, `Longitude`, `Share of civilians`, `Attacks on civilians, deaths` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
