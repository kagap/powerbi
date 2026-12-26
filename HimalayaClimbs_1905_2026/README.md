# Climbing the Himalaya: summits and deaths, 1905 to 2026

A seven-page Power BI report on 96,979 climbers on 11,956 expeditions in the Nepal Himalaya, 1905 to 2026: peaks, Everest, deaths, nations and women.

The look is **a woodcut in ink blue and vermilion: one mountain climbed page by page, with the altitude scale as the navigation**. The charts are native Power BI visuals set into the snow and the sky; the background is one drawn picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Valley | Climbers by year and the share of women by decade, at the foot of the mountain |
| Icefall | **Causes of the 1,194 deaths** and the height at which people died |
| High camp | The eight main peaks over 8,000 metres: the death rate and the share that reached the summit |
| Ridge | **More reach the top, fewer die**: both shares by decade |
| Summit | Everest: summits by year and by nation, and how few were made without bottled oxygen |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **Climbing in the Himalaya has become far more successful and far less deadly.** In the 1970s 23% of the climbers above base camp reached the top and 4.0% died; in the 2020s it is 67% and 0.45%. On Everest 82% now reach the top, against 10% in the 1980s. Of its 14,548 summits 221 were made without bottled oxygen. The danger is elsewhere: among the main 8,000-metre peaks of Nepal the death rate is highest on Annapurna I (3.6%), then Dhaulagiri I and Kangchenjunga (3.0%), against 1.2% on Everest and 0.5% on Cho Oyu. Avalanches killed the most people (384), then falls (347). Women are 14% of the climbers in the 2020s.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `HimalayaClimbs.pbip` from this folder (or `HimalayaClimbs.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

The Himalayan Database (https://www.himalayandatabase.com), the free public download, retrieved on 23 December 2026. Copyright of the Himalayan Database; the website gives no licence for reuse, so please go to the source for the data itself. Prepared: members, expeditions and peaks joined, codes turned into words, names, exact ages and expedition codes left out.

**Things to keep in mind.** The expeditions to the peaks of the Nepal Himalaya in the Himalayan Database, started by the journalist Elizabeth Hawley, as of 10 December 2026. A row is one person on one expedition, so somebody who went ten times is counted ten times. The database covers Nepal and the peaks on its borders: K2, Nanga Parbat and the other mountains of Pakistan are not in it. The share of success is the number of people with a summit divided by the people who climbed above base camp; the rate of death is the deaths above base camp divided by the same number. A summit counts once for a person and an expedition. The autumn and winter of 2026 are not complete. Early expeditions are known less well, and hired climbers were written down less carefully than members in the past. No names of people are in this report; the nation is the citizenship, and the first one if there are two. The rate of death is a rate for a climber on one expedition, not for a life of climbing. The altitude scale at the left edge is drawn to scale in metres; the places of the camps on it are only a picture.

## Measures

`Climbers`, `Summits`, `Share with a summit`, `Deaths`, `Death rate`, `Expeditions`, `Peaks tried`, `Share of women`, `Summits with oxygen`, `Height (m)` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
