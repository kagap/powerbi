# Climbing the Himalaya: summits and deaths, 1905 to 2026

A seven-page Power BI report on 96,979 climbers on 11,956 expeditions in the Nepal Himalaya, 1905 to 2026: peaks, Everest, deaths, nations, women and winter.

The look is **the Himalaya before sunrise: snow peaks under stars and the pages as prayer flags on a string**. The charts are native Power BI visuals; the header is one picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Base camp | Five cards, summits by year and by peak, the share of success and the death rate by decade |
| Peaks | **The peaks over 8,000 metres compared**, success against danger, and success by height and season |
| Everest | Summits by year and side, deaths by year, bottled oxygen and nations |
| Deaths | Causes of death, **cause by height**, deaths by year and by peak |
| Climbers | Nations, the share of women, success by age and the winter summits |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **Climbing in the Himalaya has become far more successful and far less deadly.** In the 1970s 23% of the climbers above base camp reached the top and 4.0% died; in the 2020s it is 67% and 0.45%. On Everest 82% now reach the top, against 10% in the 1980s. Of its 14,548 summits 221 were made without bottled oxygen. The danger is elsewhere: among the main 8,000-metre peaks of Nepal the death rate is highest on Annapurna I (3.6%), then Dhaulagiri I and Kangchenjunga (3.0%), against 1.2% on Everest and 0.5% on Cho Oyu. Avalanches killed the most people (384), then falls (347). Women are 14% of the climbers in the 2020s. In winter on the 8,000-metre peaks before 1990 no nation had more summits than Poland (15).

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `HimalayaClimbs.pbip` from this folder (or `HimalayaClimbs.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

The Himalayan Database (https://www.himalayandatabase.com), the free public download, retrieved on 23 December 2026. Copyright of the Himalayan Database; the website gives no licence for reuse, so please go to the source for the data itself. Prepared: members, expeditions and peaks joined, codes turned into words, names, exact ages and expedition codes left out.

**Things to keep in mind.** The expeditions to the peaks of the Nepal Himalaya in the Himalayan Database, started by the journalist Elizabeth Hawley, as of 10 December 2026. A row is one person on one expedition, so somebody who went ten times is counted ten times. The database covers Nepal and the peaks on its borders: K2, Nanga Parbat and the other mountains of Pakistan are not in it. The share of success is the number of people with a summit divided by the people who climbed above base camp; the rate of death is the deaths above base camp divided by the same number. A summit counts once for a person and an expedition. The autumn and winter of 2026 are not complete. Early expeditions are known less well, and hired climbers were written down less carefully than members in the past. No names of people are in this report; the nation is the citizenship, and the first one if there are two.

## Measures

`Climbers`, `Summits`, `Share with a summit`, `Deaths`, `Death rate`, `Expeditions`, `Peaks tried`, `Share of women`, `Summits with oxygen`, `Height (m)` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
