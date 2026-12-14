# How much warmer are 40 big cities? 1850 to 2026

A seven-page Power BI report on the **monthly mean temperatures of 40 big cities** from the long station records of NOAA's Global Historical Climatology Network (GHCN-M version 4): **70,846 months from 1850 to November 2026**, each as an anomaly against the same station's 1961 to 1990 average. One station was chosen for every city, the one with the longest record near the centre, among the stations with at least 100 years that are still running.

The look is warming stripes: **a dark bar with a row of 100 stripes under it, one for every year from 1926 to 2025, coloured from the data** (the average anomaly of the cities that have the year: blue colder, red warmer than 1961 to 1990), a warm grey page, and a diverging blue to red scale in every heat table. A collapsible Filters pane on the right filters by continent, country, city, climate zone, season and period.

| Page | What it shows |
|---|---|
| Stripes | Five cards (cities, anomaly in 2025, warming since 1951-1980, the warmest year, the share of warm months since 2001), **the warming stripes of every continent from 1926 to 2025**, the anomaly by year, by decade, by continent and by climate zone |
| Cities | **A table of the cities: 2001-2025 against 1951-1980**, warming against latitude for every city, and how long each record is |
| Decades | **A heat table of every city by decade**, the share of warm months by decade and the warming since 1901-1930 by continent |
| Seasons | The anomaly by year and season, by season and period, a heat table of season by decade and the warming by season |
| Records | The warmest and the coldest years, the share of warm months by year and the average temperature of each city |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **the cities got warmer in every decade since the 1970s**. Against 1961-1990 the average anomaly of the cities was about -0.9 degrees in the 1880s and is +1.9 degrees in 2025; the warmest years are 2024 (+2.1), 2025, 2023 and 2026 (to November, +1.9 each). 2001 to 2025 is 1.4 degrees warmer on average than 1951 to 1980, most in Kyiv (+2.1), Saint Petersburg (+2.0), Helsinki and Geneva (+1.9) and least in Chennai (+0.6), Kolkata (+0.6) and Honolulu (+0.8); by continent Europe warmed 1.6 degrees and Oceania 0.9, and by climate zone the tropics 1.0 and the mid and high latitudes 1.6. Winters warmed the most (1.6 degrees). 82% of the months since 2001 were warmer than the 1961-1990 normal, against 47% over the whole record. These are the stations of cities (often airports), with the heat of the city in them, and the file is NOAA's adjusted version.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `CityWarming.pbip` from this folder (or `CityWarming.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 70,846 city-months), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

NOAA National Centers for Environmental Information, Global Historical Climatology Network monthly (GHCN-M) version 4.0.1, mean temperature, the quality-controlled adjusted file `ghcnm.tavg.latest.qcf.tar.gz` (44 MB), data of 13 December 2026, retrieved on 14 December 2026 (<https://www.ncei.noaa.gov/pub/data/ghcn/v4/>). NOAA climate data is public domain (stated from memory and not re-read when this report was made); the citation asked for is Menne et al., GHCN-Monthly version 4.
Preparation, stated on the About page: 40 cities and one station for each chosen, the anomaly against 1961-1990, the climate zone, season, period and decade added, and the stripes of the header coloured from the yearly average anomaly of the cities (a scale of plus and minus 2.5 degrees).
**Things to keep in mind.** The record of the early years is made of fewer cities (13 in 1850, 28 in 1880, 33 in 1900 and about 37 since 1950), so the average of all cities in the early years is not the same set as today. Some stations are not in the city (Amsterdam is De Bilt, New York is Newark, Los Angeles is Long Beach, Vancouver is Blaine, Seoul is Incheon). The data is NOAA's homogenised file, adjusted for breaks such as a move of the station. 2026 has eleven months. The seasons are meteorological and follow the hemisphere.

## Measures

`Average temperature (°C)`, `Anomaly (°C)`, `Cities`, `Anomaly 2001-2025 (°C)`, `Anomaly 1951-1980 (°C)`, `Warming since 1951-1980 (°C)`, `Anomaly in 2025 (°C)`, `Anomaly colour (°C)`, `Share of warm months`, `Years of record`, `Latitude (average)`, `Anomaly 1901-1930 (°C)`, `Warming since 1901-1930 (°C)`, `Warmest year (°C)`, `Coldest year (°C)` and `Share of warm months since 2001` are defined, with their DAX, on the About page.
The project was generated with a script and checked in Power BI Desktop 2.160. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
