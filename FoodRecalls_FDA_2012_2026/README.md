# Food recalls in the United States, 2012 to 2026

A seven-page Power BI report on the **FDA's enforcement reports for food**: one row for every product recalled between the report of 20 June 2012 and the report of 18 November 2026, **29,633 products in 7,971 recall events by 5,529 firms**, from openFDA.

The look is a food label: **white and black with a heavy rule under a heavy title**, square cards with black frames, the pages as a row of plain words, and one alert colour, red, for the FDA's classes and heat. A collapsible Filters pane on the right filters by class, reason, food, region, state, firm, status, notification and reach.

| Page | What it shows |
|---|---|
| Recalls | Five cards (products, events, firms, Class I share, nationwide share), products by year and class, by reason and by food, and events by year |
| Reasons | **A heat table of the reason by year**, a ribbon of the reasons by year, allergen, Listeria and Salmonella recalls by month and the share of each class by reason |
| Foods | A treemap and a table of the food groups, **a heat table of food against reason** and the share of each class by food |
| Places | **A tile map of the states of the recalling firms** (one square a state), products by region, events by state and the firms with the most recalled products |
| Response | The median days from the start of a recall to the FDA's classification by year and by class, how far the products went and the products per event by year |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **a third of recalls are Class I and the biggest reason is an allergen that was not on the label**. 44.0% of the products are Class I (serious harm or death possible), 20.2% went nationwide and the median time from the start of a recall to the FDA's classification is 38 days. By the rules of this report 8,068 products (27%) were recalled for an undeclared allergen or sulfite, 7,501 for Listeria and 3,549 for Salmonella. Counting products, 2017 is the peak (3,203 products), counting events 2016 (782 events); a single firm, Garden-Fresh Foods, accounts for 633 products in 10 events. Firms in California (1,352 events), New York (706) and Texas (500) recall most often. These are counts of recalls, not of illnesses, and they say nothing about which foods are safer.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `FoodRecalls.pbip` from this folder (or `FoodRecalls.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 29,633 recalled products), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

U.S. Food and Drug Administration, openFDA, Food Enforcement Reports (<https://api.fda.gov/food/enforcement.json>), all reports from 2012 to 18 November 2026, 46 requests of up to 1,000 records, retrieved on 27 November 2026. The openFDA data are public data of a U.S. government agency (the openFDA terms put them in the public domain under CC0, stated from memory and not re-read when this report was made).
Preparation, stated on the About page: the date made from the report date, the reason and product groups, the region of the state, the tile grid of the states, the way the firm was notified, the reach, the days to classify and a short product text added; firm names shortened and written in title case.
**Things to keep in mind.** The date is the date of the enforcement report, not the day the firm began the recall, so 2012 starts in June and 2026 ends in November. A recall event is one action by one firm and can cover many products, so the count of products depends on how many products a firm lists. The class is the FDA's own. The reason group and the product group are rules of this report (key words searched in the text of the reason and the product description, in a fixed order), not an FDA classification. The state and region are those of the recalling firm, not of the places where the food was sold. One row with a class not yet given is left out.

## Measures

`Recalled products`, `Recall events`, `Firms`, `Class I share`, `Nationwide share`, `Median days to classify`, `Products per event`, `Class I products`, `Allergen recalls`, `Listeria recalls`, `Salmonella recalls`, `Recalled products in 2025`, `Recall events in 2025` and the state tile label are defined, with their DAX, on the About page.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
