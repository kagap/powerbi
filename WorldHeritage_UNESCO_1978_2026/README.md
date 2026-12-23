# World Heritage, 1978 to 2026

A seven-page Power BI report on the 1,273 UNESCO World Heritage sites in 174 countries: a map of dots, countries, a timeline, the ten criteria and the sites in danger.

The look is **an aqueduct at dusk: every arch is a page and the open one is lit, cobalt and terracotta**. The charts are native Power BI visuals; the header is one picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Map | Five cards and **a map of every site drawn as dots** (no map service) |
| Countries | Countries and regions by number of sites, and the protected area |
| Timeline | New sites by year and kind, the sites so far, and regions by decade |
| Criteria | Sites by criterion, by criterion and region, and the criteria met per site |
| In danger | **The 58 sites in danger with the year they went on the list**, by country and region |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **Almost half of the list is in Europe and North America**: 591 of the 1,273 sites. Italy has 62, China 61, France 56 and Poland 18, four of them shared. 991 sites are cultural, 240 natural and 42 mixed. The most common reason is a type of building or landscape (criterion iv, 656 sites). 58 sites are in danger, 25 of them in the Arab States, which is 24.5% of the sites there and 1.2% in Europe and North America. 2000 was the busiest year with 61 new sites. The French Austral Lands and Seas alone make up a third of the protected area.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `WorldHeritage.pbip` from this folder (or `WorldHeritage.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

UNESCO World Heritage Centre, World Heritage List (https://whc.unesco.org/en/list/xls/, 2.9 MB), retrieved on 23 December 2026. The list is copyright of the UNESCO World Heritage Centre; its terms were not re-read when this report was made. Prepared: one row for each site, country and criterion, the names cleaned, the year on the danger list read from the notes.

**Things to keep in mind.** The World Heritage List of UNESCO as it stands in December 2026: 1,273 sites in 174 countries. A site can be in several countries and meet several of the ten criteria, so the table has one row for each site, country and criterion, and every measure counts a site once. The sum over countries, regions or criteria is therefore higher than the total. The year is the year a site was first put on the list. Sites taken off the list are not in the data. 40 sites have no coordinates in the file and are missing on the map (they are in all the counts); a site spread over several places is one dot. The region of a shared site is the region of each of its countries. The area is the area of the site itself without the buffer zone, 18 sites have none, and the large ones are mostly sea. In danger is the List of World Heritage in Danger. The country names are shortened, and one entry is Jerusalem, which the list keeps as a site proposed by Jordan and not under a country.

## Measures

`Sites`, `Countries with a site`, `In danger`, `Share natural`, `Shared sites`, `Area (thousand km²)`, `Criteria per site`, `Latitude`, `Longitude`, `Sites so far`, `Share in danger`, `Years on the danger list` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
