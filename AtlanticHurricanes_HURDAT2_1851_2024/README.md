# Atlantic storms, 1851 to 2024

A seven-page Power BI report on the 1,991 tropical and subtropical cyclones recorded in the Atlantic from 1851 to 2024 in the National Hurricane Center's best-track database (HURDAT2), 55,230 positions in all. **993 of the storms reached hurricane strength (64 knots or more), 338 were major hurricanes (category 3 or more) and 42 reached the wind speed of category 5.** The strongest wind in the file is 165 knots (Allen, 1980) and the lowest pressure 882 millibars (Wilma, 2005, then Gilbert 1988 at 888 and an unnamed storm of 1935 at 892).

The look is a storm at sea: a deep sea-blue page, **a floating dark card with the title and the pages**, sea green and amber, and a collapsible **Filters pane** (peak group, category, zone, era and more). Hovering over a bar, slice or point shows a small summary card (a tooltip page).

| Page | What it shows |
|---|---|
| Seasons | Five cards with sparklines (storms, hurricanes, major hurricanes, strongest wind, accumulated cyclone energy), storms by year stacked by the strength they reached, the same as a donut, the accumulated cyclone energy (ACE) by year and the share of storms that became hurricanes by decade |
| Tracks | **The tracks of the twelve most intense storms** (lowest pressure): a dot for every six-hourly position, a density map of where hurricane-force winds have been (a dot for every four-degree cell) and the ACE by zone |
| Intensity | Positions by category, the share of storms by peak group and decade (100% stacked columns), the strongest wind and the lowest pressure by decade, and the positions by status |
| Calendar | **A heat table of calendar month by decade**, the share of the positions in each month for each era (three lines), the ACE by month (area) and the landfalls by decade |
| Records | Two tables of every storm: the most ACE and the strongest winds, with their peak group, lowest pressure and landfalls |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **the season is short**: August to October hold 79.9% of all positions (September alone 38.8%), June to November 97.2%. The highest ACE years are 1933 (259), 2005 (248), 1893 (231) and 1926 (230), and the busiest years had 31 storms (2005 and 2020), with 15 hurricanes in 2005 and 14 in 2020. The storms with the most energy are an unnamed one of 1899 (ACE 74), Ivan 2004 (71), Irma 2017 (65), an unnamed one of 1893 (64) and Isabel 2003 (63). **The count of storms rises a lot, but mostly because of better detection**: 8.6 storms a year in 1851 to 1965, when ships and coasts were the only observers, against 17.8 in 2000 to 2024, while the share that became hurricanes fell from 60% to 36% in 1966 to 1999 and 44% since 2000, as weak storms started to be found. The 42 storms of category 5 strength begin with an unnamed one in 1924 and include Camille 1969, Gilbert 1988, Andrew 1992, Mitch 1998, Katrina, Rita and Wilma in 2005, Irma and Maria in 2017, Dorian 2019, Ian 2022 and Beryl and Milton in 2024. The file marks 1,167 landfalls, most in the 2000s (157) and 2010s (131).

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `AtlanticStorms.pbip` from this folder (or `AtlanticStorms.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 55,230 storm positions), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

NOAA National Hurricane Center, HURDAT2 Atlantic best-track database 1851 to 2024 (<https://www.nhc.noaa.gov/data/#hurdat>), the file `hurdat2-1851-2024-040425.txt` of 4 April 2025, retrieved on 3 November 2026. NOAA data are US government data and in general free to use with the source acknowledged; the exact terms were not re-read when this report was made.
Preparation, stated on the About page: the header and position lines were turned into one table, latitude and longitude into numbers (west is negative), the missing values (-999) into blanks, and the category, peak group, era, decade, zone, map cell and ACE term added.
**Things to keep in mind.** The records before 1966 were made without satellites: storms that stayed at sea were often missed, winds are reconstructions, and the pressure is missing for 93% of the positions before 1966, for 37% from 1966 to 1999 and for none from 2000, so counts and strengths over the years are not strictly comparable. The storm columns (peak wind, lowest pressure, peak category) repeat on every row of a storm, so storms are counted as distinct storms. A hurricane is a storm with a peak wind of 64 knots or more, a major hurricane 96 knots or more. ACE is the squared wind of every six-hourly position of a tropical or subtropical storm at 34 knots or more, divided by 10,000. The zones are rough boxes of longitude and latitude and the map cells are four degrees wide. Storms without a name are labelled Unnamed with their number and year, and names are reused, so a storm is shown with its year. A landfall is a position the NHC marks as the centre crossing a coast, and one storm can have several. The 2025 season is not in the file.

## Measures

`Storms`, `Hurricanes`, `Major hurricanes`, `Strongest wind (kt)`, `Lowest pressure (mb)`, `Accumulated cyclone energy`, `Landfalls`, `Average wind (kt)`, `Share that became hurricanes`, `Storm-days`, `Storms a year` and `Share of the positions in the month` are defined in the model and listed with their DAX on the About page; the number of positions is a count of rows.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
