# The world's chess players, December 2026

A seven-page Power BI report on all 576,961 players of the FIDE rating list of December 2026: federations, women, ages and masters.

The look is **a chessboard: the pages are the squares of the first file with a piece on each, ivory cards on an ebony page**. The charts are native Power BI visuals; the header is one picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Board | Five cards, players by rating and sex, by federation and continent, active and inactive |
| Nations | **Federations by the average of their ten best**, many players against strong players, and grandmasters |
| Women | The share of women by age, open title and federation, and the average rating by age |
| Ages | Players by age, the share under 20 and a heat table of age by rating |
| Masters | The strongest active players, players by title and grandmasters by age |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **A quarter of the rated players are under 20, and one in nine is a woman or a girl.** The share of girls is 20% under the age of 10 and falls to 6% between 40 and 49 and 2.5% from 70. India has the most players (58,608), Russia the most grandmasters (183 of 1,907), and the United States the strongest ten (2720 on average, ahead of India with 2701). Poland is sixth by players (17,064), with 56 grandmasters and 13.5% women. Only 39% of the players are active. Magnus Carlsen leads the active players with 2804.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `ChessPlayers.pbip` from this folder (or `ChessPlayers.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

FIDE, the standard rating list of December 2026 (https://ratings.fide.com/download_lists.phtml, standard_rating_list.zip, 13.5 MB), retrieved on 23 December 2026. The data belongs to FIDE; its terms were not re-read when this report was made. Prepared: the text file cut into columns, federation codes turned into names, players below the top grouped.

**Things to keep in mind.** Every player on the FIDE standard (classical) rating list of December 2026: 576,961 players of 208 federations. The 2,470 strongest (grandmasters, woman grandmasters and everyone rated 2500 or more) have a row and a name each; all the others are grouped by federation, sex, title, age, rating band and status, with the number of players and the sum of their ratings, so all the counts and averages are exact. The list starts at 1400, so the average rating is the average of rated players and not of people who play chess. The age is 2026 minus the year of birth (8,428 players have no usable year and are in the band Unknown). Inactive is the flag of FIDE for a player without a rated game for a longer time; an inactive player keeps the last rating. A title is the open title if there is one and the women's title if not. The average of the ten best uses active players with a name in this report, so it is only shown for federations with ten of them. The federation is the one a player plays for, not a nationality, and players under the FIDE flag are a group of their own.

## Measures

`Players`, `Average rating`, `Grandmasters`, `Share of women`, `Share active`, `Highest rating`, `Average of the ten best`, `Titled players`, `Average age`, `Share under 20` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
