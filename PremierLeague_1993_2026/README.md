# Premier League, 1993/94 to 2025/26

A seven-page Power BI report on every English Premier League match from the 1993/94 season to the 2025/26 season: **12,704 matches (31 seasons of 380 and the first two of 462), 51 clubs, 25,408 rows (one for each team in each match)**. 45.6% of the matches were won by the home team, 25.6% were drawn and 28.8% won by the visitors, with 2.70 goals a match. Man United won 12 titles in these 33 seasons, Man City 8, Chelsea 5, Arsenal 4 (the last in 2025/26 with 85 points), Liverpool 2 and Blackburn and Leicester 1 each.

The look is a football pitch: **a bar of mown stripes with a white touchline**, the pages as white boards and a yellow card for the open one, and white cards on a pale green page, with a collapsible **Filters pane** (team, season, venue, result and more). Hovering over a bar, slice or point shows a small summary card (a tooltip page).

| Page | What it shows |
|---|---|
| Seasons | Five cards with sparklines (matches played, goals per match, home win share, draw share, clubs), goals per match by season, the home win, draw and away win shares by season (lines), the home advantage in points per match by season and how home matches end (donut) |
| Table | **A bump chart of the league positions of eight big clubs** (1 is the champion, at the top) and a table of all clubs with seasons in the league, points per match, win rate, goal difference, seasons as champions and best finish |
| Points | **A heat table of every club's points in every season** (51 clubs by 33 seasons) |
| Style | Shots per match with the conversion rate, yellow cards per team per match, a scatter of goals conceded against goals scored for every club and red cards per 100 team matches, all from 2000/01 where the data starts |
| Referees | A table of the referees (matches, yellow and red cards, fouls, home win share), goals per match by weekday and comeback wins by season |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **the most points in a season are 100 by Man City in 2017/18** (with 106 goals and a goal difference of +79), ahead of Liverpool's 99 in 2019/20 and City's 98 in 2018/19, and the fewest are 11 by Derby in 2007/08, then Southampton's 12 in 2024/25 and Sunderland's 15 in 2005/06. Goals per match went from 2.45 in 2006/07 to 3.28 in 2023/24, and the Friday and Sunday matches are the highest scoring (2.81 goals) against 2.61 on Thursdays. The home advantage was 0.81 points a match in 2009/10 (a home win share of 50.8%) and had disappeared in 2020/21, when the home team won 37.9% and the visitors collected 0.07 points a match more than the hosts, a season largely played without crowds. 510 matches were won by a team that was behind at half-time. Yellow cards per team per match rose from 1.57 in 2000/01 to 1.87 in 2025/26 while the fouls fell from 13.5 to 10.8 and the red cards from 8.3 to 5.1 per 100 team matches. M Dean refereed the most matches (529), and among referees with 200 matches or more P Bankes (1.97) and R Jones (1.93) showed the most yellow cards per team and M Halsey (1.03) the fewest.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `PremierLeague.pbip` from this folder (or `PremierLeague.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 25,408 team matches), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

football-data.co.uk, English Premier League results (<https://www.football-data.co.uk/englandm.php>), the 33 files `mmz4281/9394` to `2526` / `E0.csv`, retrieved on 3 November 2026. The site offers the files for free use and asks for the source to be named; no licence text was read, so check the terms before reusing the data.
Preparation, stated on the About page: the 33 seasons were joined, the dates read in both of their formats, each match was turned into a home row and an away row, and the result, points, half-time position, weekday and era were added. A few files have rows with more fields than their header; they were read up to the header's length, so that no match was lost.
**Things to keep in mind.** Every match appears twice, once for each team, and the matches played measure counts it once; on the Referees page the team matches column counts two rows for every match the referee took (529 matches for M Dean are 1,058 rows). Shots, shots on target, corners, fouls, cards and the referee are in the files only from 2000/01 and are empty before that, and half-time scores are there for two thirds of the matches of the first seven seasons. **The shots on target show a break**: from 2013/14 they average about 4.3 a team a match against about 7.1 before, with the same number of shots, which looks like a change in how the data provider counts them, so shot accuracy is not comparable across that break and the report charts the conversion rate (goals per shot) instead. League positions are worked out here from the matches (points, then goal difference, then goals scored) and ignore points taken away for breaking the rules, for example from Everton and Nottingham Forest in 2023/24, so a position can differ from the official table. The 2025/26 season runs to 24 May 2026, and the 1992/93 season, the first of the Premier League, is not in the data.

## Measures

`Matches played`, `Clubs`, `Goals per match`, `Home win share`, `Draw share`, `Away win share`, `Points per match`, `Win rate`, `Goals scored per match`, `Goals conceded per match`, `Goal difference`, `Total points`, `Rank score` and `League position` (with `League position (axis)` for the bump chart), `Seasons as champions`, `Seasons in the league`, `Best finish`, `Shots per match`, `Shot accuracy`, `Conversion rate`, `Yellow cards per team per match`, `Red cards per 100 team matches`, `Fouls per team per match`, `Clean sheet share`, `Comeback wins`, `Corners per match`, `Shots on target per match` and `Home advantage (points per match)` are defined in the model and listed with their DAX on the About page; the number of team matches is a count of rows.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
