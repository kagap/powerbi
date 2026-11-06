# House prices in the UK, 1968 to 2026

An eight-page Power BI report on the **UK House Price Index** from HM Land Registry: the average price of a home for the United Kingdom and its four nations (monthly from April 1968), for the nine English regions and for 360 local authorities (monthly from 1995, a few from later), **up to August 2026**, with the price by type of home (detached, semi-detached, terraced, flat), by type of buyer and by new-build or existing, the change in 12 months and the number of sales. A row is one area in one month: 140,653 rows.

The look is a city skyline: **a sky-blue header with two rows of buildings along its foot**, the title and the page buttons above it, slate and orange on a warm white page, and a heat colour from blue (falling) through white to orange (rising). A collapsible Filters pane on the right filters by level, nation, decade, price band and area.

| Page | What it shows |
|---|---|
| Prices | Five cards (UK price in August 2026, growth since 2000, the change in 12 months, UK sales in 2025, areas), the price of the UK and its four nations by month, by decade, the 12-month change and sales by year |
| Regions | The price of the nine English regions by month, the price in August 2026 by region and nation, the index of the four nations (January 2023 = 100) and a table of ten-year growth |
| Homes | The price of detached, semi-detached, terraced and flat homes, the new-build premium, **a scatter of detached against flat price for every local authority** and where a flat costs the most |
| Buyers | First-time buyers against former owner-occupiers (England), new-build against existing homes, the cash share of sales by nation and the new-build premium by year |
| Local | **Ten-year growth against the price in 2016 for 360 local authorities**, a treemap of sales, the dearest and the cheapest authorities |
| Shocks | **A heat table of the 12-month change by year** for the nations and regions since 1996, the change by month and the worst year of each region |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **prices rose, fell and rose again, unevenly**. The UK average price in August 2026 is £273,037, its highest in the series, and 231% above the average of 2000 (£82,534); in 12 months it moved by 0.9%. The 12-month change was lowest at -15.6% in February 2009 (the worst year of Northern Ireland was -29.3%) and the number of sales fell from 1.43 million in 2007 to 0.70 million in 2009 (960,787 in 2025). London (£554,430) is the dearest nation or region and the North East (£165,640) the cheapest; Kensington and Chelsea (£1,204,072) is the dearest of the 360 local authorities and Inverclyde (£114,526) the cheapest. In ten years to August 2026 prices rose in 349 of the 360 authorities, most in Derry City and Strabane (87%), Oldham (86%) and Causeway Coast and Glens (85%), and fell in 11, among them City of Aberdeen (-30%), Westminster (-15%) and the City of London (-13%). The new-build premium is 28% in June 2026 (17% at its lowest in January 2010).

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `HousePricesUK.pbip` from this folder (or `HousePricesUK.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 140,653 area-months), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

HM Land Registry, UK House Price Index, the full data file `UK-HPI-full-file-2026-08.csv` from the UK House Price Index data downloads (publicdata.landregistry.gov.uk), data to August 2026, retrieved on 6 November 2026. The data is published under the Open Government Licence v3.0 (stated from memory of its page and not re-read when this report was made); the index contains HM Land Registry data and information from the Office for National Statistics, the Registers of Scotland and Land and Property Services Northern Ireland, which the licence statement asks to credit.
Preparation, stated on the About page: the levels were set up (the UK and its four nations, the English regions, the local authorities), the decade and price band columns added, and the columns renamed and rounded; prices are whole pounds.
**Things to keep in mind.** Prices are in pounds and not adjusted for inflation, and the index is 100 in January 2023. The overlapping groups of the source (Great Britain, England and Wales, the counties and the inner and outer London groups) are left out so that nothing counts twice. The sales of the last months are incomplete in the source (the last two months have none and the months before are revised later). The types of buyer (first-time buyers, cash and mortgage) start in 2012 and exist only for England, Scotland and Wales; the types of home start in 1995 for England and Wales, in 2004 for Scotland and in 2005 for the UK total and Northern Ireland. A year in a chart is the mean of its months (sales are summed), and 2026 is eight months.

## Measures

`Average price (£)`, `Price index`, `Sales`, `Change in 12 months (%)`, `UK price in August 2026 (£)`, `UK price in 2000 (£)`, `Price growth since 2000`, `Price in August 2026 (£)`, `Price in August 2016 (£)`, `Growth in ten years`, the prices by type of home and buyer, `New-build premium`, `Cash share of sales`, `Areas`, `UK change in 12 months in August 2026 (%)`, `UK sales in 2025`, the lowest and highest 12-month change, the colour measure and the August 2026 prices by type are defined, with their DAX, on the About page.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
