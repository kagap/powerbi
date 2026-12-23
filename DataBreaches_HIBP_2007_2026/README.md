# Data breaches: what leaked, 2007 to 2026

A six-page Power BI report on 1,060 data breaches with 18.1 billion accounts from Have I Been Pwned: the largest, what leaks, how long until it is known, and passwords.

The look is **a case file: a manila folder on a dark desk, typewriter letters, redacted lines and a red stamp**. The charts are native Power BI visuals; the header is one picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Case file | Five cards, the largest breaches, and breaches and accounts by year |
| What leaks | **How often each kind of data is in a breach**, and the groups of data by year |
| Delay | The time from the breach to its entry in the database, by size and by year, and the longest hidden |
| Passwords | The share of breaches with passwords by year and size, and the largest of them |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **Fewer breaches hold passwords than before.** 64% of all breaches do, but 87% of those added in 2016, 45% in 2024 and 2025 and 20% in 2026. An email address is in 99%, a name in 54%, a phone number in 37%. Half of the breaches were added more than 126 days after they happened, and 163 more than three years later; the longest is the RuneScape Boards breach, 5,201 days. Ten breaches hold 40% of all accounts, the largest (Synthient credential stuffing data, 2025) 1.96 billion. The delay is the time to the entry in this database, not to the discovery.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `DataBreaches.pbip` from this folder (or `DataBreaches.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

Have I Been Pwned, the public list of breaches (https://haveibeenpwned.com/api/v3/breaches, 1.1 MB), retrieved on 23 December 2026. The source publishes its breach data under the Creative Commons Attribution 4.0 licence (stated from memory and not re-read when this report was made). Prepared: one row for each breach and kind of data, the group of data, size band, delay and source added.

**Things to keep in mind.** The breaches loaded into Have I Been Pwned up to 20 December 2026: 1,060 breaches with 18.1 billion accounts. A row is one breach and one kind of data that was in it, so the breaches are counted once and the accounts of a breach are added once. An account is an address in one breach: the same person is counted in every breach they are in, so the sum is not a number of people. The list holds the breaches that reached this one database and says nothing about those that did not. Three breaches that the source marks as fabricated are left out. The names of the 95 breaches that the source marks as sensitive are withheld in this report. The year is the year the breach happened; the delay is the time from the breach to the day it was added to the database, so breaches of the last years can only have short delays. The groups of data are a rule of this report applied to the 160 or so kinds of data that the source names.

## Measures

`Breaches`, `Accounts (billion)`, `Largest breach (million)`, `Share with passwords`, `Median days until known`, `Accounts (million)`, `Share of breaches`, `Kinds of data in a breach` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
