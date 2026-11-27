# What the world grows and raises, 1961 to 2024

A seven-page Power BI report on the **FAOSTAT crops and livestock products** of the UN Food and Agriculture Organization: the production in tonnes and, for crops, the area harvested of **the 47 largest primary crops and livestock products, for 209 countries and areas, every year from 1961 to 2024** (297,161 rows).

The look is a field: **a wheat-coloured header with three furrows of soil under it**, the title and the open page in crop green, earth brown for the second colour and a hay-coloured page. A collapsible Filters pane on the right filters by region, group, item, decade, subregion and country.

| Page | What it shows |
|---|---|
| Harvest | Five cards (production in 2024, growth since 1961, area harvested in 2024, countries, items), production by year and group (stacked areas), by region, and the largest groups and items in 2024 |
| Staples | **The yield of wheat, rice, maize, soya beans, barley and sorghum by year**, the production and area of wheat, rice, maize, soya beans, potatoes and barley, and **a heat table of the yield of each crop by decade** |
| Producers | A treemap of the producers in 2024, a table of the producers (2024, share, growth since 1961), **wheat in 2024: yield against area for every country** and the top wheat producers |
| Regions | **The share of each region by year**, production by subregion, a heat table of region by group and cereal yield by region |
| Growth | Growth in production since 1961 and in yield since 1961 for every item, and production by decade and group |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **the same land gave much more**. The tonnage of the 47 items rose from about 2,660 million tonnes in 1961 to 10,426 million in 2024 (up 293%), on 1,226 million hectares of crop area in 2024. World wheat went from 222 to 798 million tonnes while its yield rose from 1.1 to 3.6 tonnes per hectare, maize from 205 to 1,218 million tonnes (yield 1.9 to 5.8), rice from 216 to 820 million tonnes (yield 1.9 to 4.8) and soya beans from 27 to 398 million tonnes. In 2024 China (1,862 million tonnes of these items), India (1,440), Brazil (1,196) and the United States (860) lead, and for cereals the yield is 7.6 tonnes per hectare in Northern America against 1.9 in Africa. Among the 47 items chicken meat grew by 1,593% and oil palm fruit by 2,967% since 1961.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `Harvest.pbip` from this folder (or `Harvest.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 297,161 rows), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

Food and Agriculture Organization of the United Nations, FAOSTAT, Crops and livestock products (QCL), the bulk download `Production_Crops_Livestock_E_All_Data_(Normalized).zip` (33.9 MB) from <https://bulks-faostat.fao.org/production/>, data 1961 to 2024, retrieved on 27 November 2026. FAOSTAT data are published under the Creative Commons Attribution-NonCommercial-ShareAlike 3.0 IGO licence (CC BY-NC-SA 3.0 IGO, stated from memory of its terms and not re-read when this report was made), so this report is for non-commercial use.
Preparation, stated on the About page: the countries and the 47 items chosen, the group of each item made from its CPC code, the UN regions added by country name, the decade and the quality (official or estimated) added.
**Things to keep in mind.** The 47 items are the largest by tonnage in 2019 to 2023 among the primary crops, meats, milks and eggs (92% of the tonnage of all primary items in 2023) with coffee, cocoa, tea, beef, chicken, pork, hen eggs, cattle milk, bananas, apples, sunflower seed and rapeseed added; cotton lint and cottonseed are left out because seed cotton, which they are made from, is in. Tonnes of very different items are added as they are. Rice is paddy rice and meat is carcass weight. The yield is worked out only over rows that have both production and area, so it is for crops. About a third of the rows are estimated or imputed by the FAO (more so in the early years and in small countries; the column Data quality tells which). The former countries (the USSR, Czechoslovakia, Yugoslavia and others) have their own series under the region Former countries, and the FAOSTAT total China is left out in favour of mainland China, Hong Kong, Macao and Taiwan Province.

## Measures

`Production (million t)`, `Area harvested (million ha)`, `Yield (t per ha)`, `Countries`, `Items`, the 2024 and 1961 figures, `Growth since 1961`, `Yield growth since 1961`, `Share of world production in 2024` and `Area harvested in 2024 (million ha)` are defined, with their DAX, on the About page.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
