# The US Congress, 1789 to 2025

A seven-page Power BI report on every member of the US House of Representatives and Senate in each Congress from the 1st (1789) to the 119th (2025 to 2027): **12,635 people in 50,935 rows, one for each member in each Congress**. The average age rose from 44.8 in the 1st Congress to 59.2 in the 119th (58.0 in the House, 64.2 in the Senate), and **the gap between the parties' average ideology, measured by DW-NOMINATE, is the widest in the data at 0.91 in the 119th Congress** (Democrats -0.38, Republicans +0.53), against a low of 0.51 in the 80th Congress (1947 to 1949).

The look is a capitol: a parchment page, **a navy bar with a row of stars and a red rule**, a serif face, blue and red for the parties and white cards, with a collapsible **Filters pane** (party, chamber, region, era and more). Hovering over a bar, slice or point shows a small summary card (a tooltip page).

| Page | What it shows |
|---|---|
| Seats | Five cards with sparklines (seat holders, members, average age, share in the first Congress, average ideology), the seat holders by party over the Congresses (stacked area), by party (donut), the share by region and era and the members by chamber and era |
| Divide | **A scatter of every member of Congress by ideology** (liberal to conservative, left to right, and the second dimension up and down) **with a play axis through the 119 Congresses**, the average ideology of the two big parties by Congress and the gap between them |
| Ages | The average age by Congress and chamber, the share of age bands by era, the average age by era and party and a table of the oldest members |
| States | **A heat table of every state's average ideology by era** (blue to the left, red to the right), the average ideology by region and by region over time |
| Careers | The share of members by experience and era (100% stacked columns), the share of first-term members by chamber, the average number of Congresses served, a funnel of the members by experience and a table of the longest careers |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **the parties moved apart**. After the smallest gap in 1947 to 1949 the distance between the parties' average positions went from 0.54 in the 90th Congress to 0.64 in the 100th and 0.91 in the 119th. Region by region the map changed too: in 1789 to 1825 the Northeast supplied 51% of the seat holders and the South 45.7%, and since 2005 the South supplies 35.5%, the West 23.6%, the Midwest 22.1% and the Northeast 18.3%. In the 119th Congress 284 Republicans, 269 Democrats and 3 independents have held seats (replacements included). **A Congress has become a place for old hands**: 24.8% of all seat holders were in their first Congress, but only 16.4% of the 119th House (8.6% of the Senate in the 118th), and the average member has served 5.8 Congresses, against 1 in the 1st. The longest careers are John Dingell Jr. of Michigan, who served 30 Congresses from 1955, and Robert Byrd and Carl Hayden with 29 each. The oldest member at the start of a Congress was Strom Thurmond, aged 99 at the 107th Congress in 2001, and seven members were 90 or older at the start of a Congress.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `Congress.pbip` from this folder (or `Congress.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 50,935 member terms), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

Voteview (<https://voteview.com/>), Lewis, Poole, Rosenthal, Boche, Rudkin and Sonnet, *Voteview: Congressional Roll-Call Votes Database*, the file `HSall_members.csv`, last modified on 23 October 2026, retrieved on 3 November 2026. Voteview offers the data for free use and asks for the source to be cited; its exact terms were not re-read when this report was made, so check them before reusing the data.
Preparation, stated on the About page: only members of the House and Senate (the Presidents are left out), the party codes turned into names, the state codes into names and Census regions, and the age, era, experience and age band added.
**Things to keep in mind.** Ideology is the first dimension of DW-NOMINATE, an estimate of each member's position from their roll-call votes, from -1 (the most liberal) to +1 (the most conservative); it is not a judgment of any person, and comparing Congresses far apart rests on the method's assumptions. The second dimension picks up the other main split among members (in the 19th century mostly slavery and regional interests). Delegates and resident commissioners are included but have no votes and so no ideology score. The date is the first of January of the year in which the Congress began, and the 119th Congress is still in progress. Age is the year the Congress began minus the year of birth. Only the Democratic, Republican, Democratic-Republican, Federalist and Whig parties and Independents are named; every other party or faction (the early Pro- and Anti-Administration groups, Jacksonians and Anti-Jacksonians and many small parties) is grouped as Other parties and factions, and the Democratic Party appears from the 25th Congress (1837), as in the source. A member who served in several Congresses has a row for each, and one who left and was replaced during a Congress gives two rows.

## Measures

`Members`, `Average age`, `Average ideology`, `Share in the first Congress`, `Average Congresses served`, `Democratic share`, `Republican share`, `Party gap`, `Oldest member`, `Youngest member`, `Ideological spread`, `Democratic ideology`, `Republican ideology`, `Congresses` and `First year` are defined in the model and listed with their DAX on the About page; the number of seat holders is a count of rows.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
