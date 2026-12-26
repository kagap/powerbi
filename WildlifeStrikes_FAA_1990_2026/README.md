# Birds against aeroplanes: wildlife strikes, 1990 to 2026

A seven-page Power BI report on 363,477 collisions of aircraft with birds and other animals reported to the FAA: species, airports, phase and height of the flight, damage and cost.

The look is **an airfield seen straight from above: a runway at another angle on every page with the key number painted on it, birds with their shadows, and the pages as taxiway signs**. The charts are native Power BI visuals; each page has one drawn background picture, and the numbers drawn in it are totals that the filters do not change. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Strikes | All 363,477 strikes as the runway number, and the reports by year |
| Species | The animals hit most often, and **the species that do damage most often** |
| Airports | A heat table of the twelve airports with the most reports by calendar month |
| Height | Strikes by height above the ground, and the share with damage by height |
| Damage | The most expensive strikes, and the share of reports with damage by year |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **The mourning dove is hit most often, but the Canada goose costs the most.** The dove was hit 19,202 times and did damage in 1.7% of the cases; the goose 2,343 times, with damage in 46% and a reported cost of 268 million dollars. The worst animal to hit is not a bird: 82% of the strikes with a white-tailed deer did damage. The two most expensive strikes were both with Canada geese, an Alaska Airlines A330 in January 2026 (65 million dollars) and the US Airways A320 that landed on the Hudson in January 2009 (54 million). August has the most strikes. Reports grew from 2,121 in 1990 to 24,457 in 2025, while the share with damage fell from 18% to 4%; more reporting of harmless strikes is a likely part of that. 58 people were killed.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `WildlifeStrikes.pbip` from this folder (or `WildlifeStrikes.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

FAA Wildlife Strike Database (https://wildlife.faa.gov), the full download, retrieved on 23 December 2026. Prepared: eight double rows dropped, the columns cut from 102 to 16, bands of height and time of day added, birds told from other animals by the species code of the source.

**Things to keep in mind.** Collisions of aircraft with wildlife reported to the Federal Aviation Administration of the United States, January 1990 to December 2026: 363,477 strikes, with the file as it stood on 18 December 2026. Reporting is voluntary and has grown a lot, so more strikes on the chart does not have to mean more collisions, and the last months are not complete. In 40 per cent of the strikes the species was not identified, and the phase, height and time of day are often missing; the charts say 'if known' and leave those out. A strike counts as damage when the report indicates damage; no word about damage counts as none, so the share is a lower limit. The cost is what was reported, repairs and other costs together, in the source's inflation-adjusted dollars; it is given for few strikes, so the true sum is higher. The 80 airports with the most strikes are named, the rest is 'Other airports'. Remarks and names from the reports are not used.

## Measures

`Strikes`, `Share with damage`, `Reported cost (million $)`, `People killed`, `Species identified`, `Strikes, species known`, `Strikes with damage`, `Strikes at the airport`, `Strikes, phase known`, `Strikes, height known`, `Strikes, time known`, `Cost of the strike (million $)` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
