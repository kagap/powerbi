# US flights in 2025: who was late, and when

A seven-page Power BI report on all 7,001,619 US domestic flights of 2025 filed by 14 airlines: delays by hour, airline, airport and cause, and the worst days.

The look is **an airport: the title on a split-flap board and the pages as yellow gate signs**. The charts are native Power BI visuals; the header is one picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Board | Five cards, the share of late flights day by day, and by hour, airline and airport |
| Hours | **A heat table of the day of the week by the hour of departure**, the average delay and cancellations by month |
| Airlines | The airlines compared, late against cancelled, and why they were late |
| Airports | The 30 busiest airports and their late flights by hour |
| Causes | Delay minutes by cause and month, the worst days and the flights cancelled for weather |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **Fly early.** 11% of the flights that leave between 5 and 8 in the morning arrive late and 32% of those between 17 and 20; on Sunday evening it is 38%. Over the year 22.3% were late and 1.5% were cancelled. The biggest cause is a plane that was already late (39% of the delay minutes given a cause), then the airline itself (32%); extreme weather is 6%. Frontier (27.9%) and PSA (27.5%) were late most often, Hawaiian (17.3%) and Delta (19.8%) least. Among the 30 busiest airports Dallas Fort Worth was the worst (28.7%) and Salt Lake City the best (15.8%). On 10 January 16% of the flights were cancelled, on 30 November 47% were late.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `FlightDelays.pbip` from this folder (or `FlightDelays.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

US Bureau of Transportation Statistics, Airline On-Time Performance, Reporting Carrier (https://transtats.bts.gov, twelve monthly files of 2025, about 350 MB), retrieved on 23 December 2026. Works of the US government are in the public domain (stated from memory and not re-read when this report was made). Prepared: the flights grouped by day, hour block, airline and airport.

**Things to keep in mind.** All 7,001,619 domestic flights of 2025 that the 14 reporting airlines filed with the US Department of Transportation. The flights are grouped by day, airline, airport of departure and block of departure hours, with counts and sums, so nothing is sampled and the shares are exact. Late means arriving 15 minutes or more after the timetable, the rule of the Department; the share of late flights is a share of the flights that arrived (cancelled and diverted flights are not in it), and the average delay counts early arrivals as zero. The hour is the scheduled hour of departure in local time. The 30 airports with the most departures are named and the other 322 are one group. Regional airlines (SkyWest, Republic, Envoy, PSA) fly for the large ones under their brands, so their delays are part of what a passenger of American, Delta or United sees. The causes are what the airlines report for late flights only: late aircraft (the same plane came in late), the airline itself, the airspace and airports (including ordinary weather), and extreme weather; security is very small and only in the table. A connection missed because of a delay is not in the data.

## Measures

`Flights`, `Share late`, `Share cancelled`, `Average delay (min)`, `Share over 2 hours late`, `Delay minutes (million)`, `The airline itself`, `Late aircraft`, `Airspace and airports`, `Extreme weather`, `Cancelled flights`, `Cancelled for weather` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
