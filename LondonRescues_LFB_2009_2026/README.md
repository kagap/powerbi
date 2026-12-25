# London's animal rescues: the fire brigade and the cat, 2009 to 2026

A seven-page Power BI report on the 14,484 call-outs of the London Fire Brigade to help an animal, January 2009 to October 2026: animals, boroughs, hours, costs and the stories.

The look is **a children's picture book: ink and watercolour, an animal in trouble and a firefighter on every page, and the pages as paw prints**. The charts are native Power BI visuals; each page has one drawn background picture, and the numbers drawn in it are totals that the filters do not change. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Cat | **Call-outs by year, cats and other animals**, as chimneys on a long roof |
| Fox | Calls for a fox by month, as the pickets of a fence, and where the fox was |
| Pigeon | Calls for a bird by the hour of the day and the month, in a net |
| Dog | **A map of London drawn from the rescues**, a dot for every square kilometre, in a pond, and the animals pulled out of water |
| Horse | The average notional cost by animal, as ladders, and **the most expensive call-outs in the brigade's own words** |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **The brigade is called to animals more than twice as often as before the pandemic**: about 600 times a year until 2019, 1,414 times in 2025 and 1,412 times in the first ten months of 2026. More than half of the calls (53%) are for a cat, and the calls for cats went from 269 in 2019 to 871 in 2025. Birds come second and peak in June, cats in July and August. A call-out costs 417 pounds on average, a horse 748. The most expensive was a cat stuck in a wall in Camden in July 2016: 3,912 pounds. Enfield has the most call-outs (651). The costs are notional, hours of an engine at a standard price.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `LondonRescues.pbip` from this folder (or `LondonRescues.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

Animal rescue incidents attended by LFB, London Datastore (https://data.london.gov.uk/dataset/animal-rescue-incidents-attended-by-lfb), Open Government Licence v3.0, retrieved on 23 December 2026. Contains public sector information licensed under the Open Government Licence v3.0. Prepared: animals grouped, time bands and map squares added.

**Things to keep in mind.** Every call-out of the London Fire Brigade to help an animal, January 2009 to October 2026: 14,484 incidents. The kind of animal is what the control room wrote down, so a kitten is counted with the cats and an animal nobody could name is 'Not recorded'. The cost is notional: the brigade multiplies the hours of the engines by a standard price that rises every year, so it is not money paid, and a rise in the average is partly a rise in that price. The position is rounded by the source, and the map counts the call-outs of a square kilometre. The descriptions are the brigade's own words; the source withholds about a fifth of them, and the report says so. 2026 has ten months only.

## Measures

`Call-outs`, `Calls for a cat`, `Calls for other animals`, `Share of cats`, `Notional cost (million £)`, `Average cost (£)`, `East (km)`, `North (km)`, `Highest cost (£)`, `Hours of the engines`, `Median cost (£)` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
