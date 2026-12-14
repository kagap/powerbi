# Meteorites of the world, 860 to 2013

A seven-page Power BI report on **NASA's Meteorite Landings** (the Meteoritical Society's database): **45,638 meteorites** with the year they fell or were found, their mass, class, whether they were seen to fall or found on the ground, and where. A row is one meteorite.

The look is a night sky: **a near-black report with a sky strip under the header that holds stars and a comet**, ember orange and gold, and one colour for each type of meteorite on the map. The map is drawn from the meteorites themselves (a dot for every 2-degree cell and type on a longitude and latitude scatter), so no map service is involved and it works in Publish to web. A collapsible Filters pane on the right filters by type, fall, area, mass class, decade and class.

| Page | What it shows |
|---|---|
| Map | Five cards (meteorites, total mass in tonnes, the heaviest in tonnes, the share seen to fall, the Antarctic share) and **a world map of cells** coloured by type and sized by the number of meteorites |
| Timeline | Meteorites by year stacked by fall and found, by decade, by year for the five richest areas and the meteorites seen to fall by year |
| Types | A treemap of the type groups, the share seen to fall by type, a table of the classes and the meteorites by mass class |
| Places | Meteorites and mass by area, **a heat table of area by decade** and the areas compared |
| Giants | The heaviest meteorites, **the 100 kg and over by year and mass (log scale)**, total mass and median mass by type |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **almost everything we have is an ordinary stone picked up on the ice or in a desert**. 87% of the meteorites are ordinary chondrites and only 2.4% (1,105) were seen to fall. 22,096 (48%) come from Antarctica, mostly found in four decades from 1970 (4,398 in the 1970s, 6,363 in the 1980s, 6,771 in the 1990s and 4,458 in the 2000s), and another 3,159 from the Arabian Peninsula and 2,478 from the Sahara and North Africa. Irons are 2.3% of the meteorites and 85% of the mass (514 of 605 tonnes), because the heaviest are irons found on the ground: Hoba (60 tonnes, found in 1920), Cape York (58 tonnes, 1818) and Campo del Cielo (50 tonnes, 1575). The heaviest meteorite seen to fall is Sikhote-Alin (23 tonnes, 1947). 284 meteorites come from the Moon or Mars. These counts say as much about where people searched as about where meteorites fall.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `MeteoriteLandings.pbip` from this folder (or `MeteoriteLandings.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 45,638 meteorites), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

NASA Open Data Portal, Meteorite Landings (<https://data.nasa.gov/dataset/meteorite-landings>, the file `Meteorite_Landings.csv`, 3.9 MB), compiled from the Meteoritical Bulletin Database of the Meteoritical Society, retrieved on 14 December 2026. NASA open data is public domain unless a dataset says otherwise (stated from memory and not re-read when this report was made).
Preparation, stated on the About page: the relict rows and the impossible year removed, the type group, mass class, area, decade and 2-degree cell added, and the column names changed.
**Things to keep in mind.** The data stops in 2013 and 290 rows have no year. 13,524 rows have no usable coordinates: they are in the counts and tables but not on the map. The type group is a rule of this report applied to the class, and the area is a rule applied to the coordinates (boxes of latitude and longitude checked in a fixed order), so the borders are rough. Where meteorites are found says as much about where people searched (the ice of Antarctica and the deserts of Oman and the Sahara are searched systematically) as about where they fall.

## Measures

`Meteorites`, `Total mass (tonnes)`, `Heaviest (kg)`, `Median mass (g)`, `Seen to fall`, `Found on the ground`, `Share seen to fall`, `Iron share`, `Cell longitude`, `Cell latitude`, `Mass in kg (log10)`, `Oldest record (year)`, `Heaviest (tonnes)` and `Antarctic share` are defined, with their DAX, on the About page.
The project was generated with a script and checked in Power BI Desktop 2.160. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
