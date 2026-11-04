# The most viewed articles of Wikipedia, 2015 to 2025

A seven-page Power BI report on the 1,000 most viewed pages of the English Wikipedia in each month from July 2015 to December 2025: **126 months, 123,591 listings of about 26,200 different articles and 71.8 billion views of the listed articles**. The listed articles collected between 6.6 and 7.6 billion views a year since 2016 (7.6 billion in 2020 and 6.6 in 2025), and **the ten most viewed articles of a month take about 10% of those views** (13.6% in 2020, 7.8% in 2021).

The look is an encyclopedia: a white page, **a pale grey sidebar with the pages as blue links**, a serif face and Wikipedia blue, with a collapsible **Filters pane** on the right (title type, rank band, appearance band and calendar month). Hovering over a bar, slice or point shows a small summary card (a tooltip page).

| Page | What it shows |
|---|---|
| Traffic | Five cards with sparklines (views in millions, articles, months, top-10 share, average views per listing), views by month, by type of title (donut) and by year, and the top-10 share by year |
| Stars | **A ribbon chart of the ten evergreens with the most views** by year, a table of the most viewed articles of all (views, months listed, best rank, months at number one) and a table of those that were number one the most months |
| Evergreens | The articles by how many months they stay in the list (one month only to more than 60), the share of views by that band and year, **a scatter of the evergreens** (views against average rank) and the biggest one-month flashes |
| Calendar | **A heat table of calendar month by year**, the views by calendar month with a line for each year, the top-10 share and the months at number one by calendar month |
| Types | The share of views by year and type of title, the articles by type, and tables of the most viewed lists and deaths pages and film, TV, music and game articles |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **a few evergreens, many flashes**. 53% of the articles are in the list for one month only and take 9.7% of the views, while the 350 articles that are in the list for more than 60 months (61 of them in every one of the 126) take 27.1%. The most viewed articles are Donald Trump (300 million views, in the list in all 126 months and 28 million in the peak month, November 2020), YouTube (252 million), Elizabeth II (196 million), Elon Musk (183 million), United States (169 million), Wikipedia (166 million), Cristiano Ronaldo (157 million) and Lionel Messi (122 million). The busiest months of the lists are March 2020 (794 million views), November 2020 (784 million) and September 2022 (749 million). Years and events take 7.4% of the views, film, TV, music and games 5.7% and lists and deaths pages 3.7%. **Read the very top with care**: the page United States Senate heads the table with 340 million views in only 16 months, and 404.php (7 months at number one) and XHamster (8) are number one more months than any person or event, which are typical signs of automated traffic that looks like browsing.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `WikipediaTop.pbip` from this folder (or `WikipediaTop.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 123,591 article listings), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

Wikimedia Foundation, Wikimedia REST API, pageviews top articles (<https://wikimedia.org/api/rest_v1/>), project en.wikipedia, access all-access, one request for each month, retrieved on 4 November 2026. Wikimedia publishes the pageviews data as open data under the CC0 public domain dedication (stated from its data pages and not re-read when this report was made). A generic client name was used for the requests and the monthly requests were spaced out after the API asked for fewer.
Preparation, stated on the About page: the 126 monthly lists were joined, the pages that are not articles (the Main Page, Special:, Wikipedia:, Portal:, Help:, File:, User: and similar) removed, the articles ranked again within each month, and the rank band, months listed, appearance band, title type and calendar month added.
**Things to keep in mind.** The totals of views are the views of the listed articles only (the thousand most viewed pages of a month), a floor and not the traffic of the whole Wikipedia. An article that is missing from a month's list had fewer views than the 1,000th page. The lists can contain automated traffic, and nothing was filtered out for being popular, so the lists also contain adult-content sites and pages. The title type is a rule of this report applied to the title only (a title that begins with List of or Deaths in; a title with a year; a title with a disambiguation in brackets such as film, TV series, album, song, band or video game; everything else) and is not a classification of the content. Power BI counts titles that differ only in capital letters once, so the number of articles in the report is 26,218. The data starts in July 2015, so 2015 has six months.

## Measures

`Views (millions)`, `Articles`, `Months`, `Average views per listing`, `Top-10 share`, `Best rank`, `Average rank`, `Months at number one`, `One-month share` and `Busiest article (millions)` are defined in the model and listed with their DAX on the About page; the number of listings is a count of rows.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
