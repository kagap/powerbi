# The dogs of New York: names, breeds and neighbourhoods

A seven-page Power BI report on 357,677 dogs with a licence in New York City: names, breeds, neighbourhoods and years of birth.

The look is **a park: the title on a wooden sign and the pages as bones on the lawn**. The charts are native Power BI visuals; the header is one picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Park | Five cards, the most popular names, the most common breeds and the dogs by borough |
| Names | Names of females and males, **names by borough and the fashions by year of birth** |
| Breeds | Breeds with their share of crosses, the fashions by year of birth and by borough |
| Neighbourhoods | The 42 neighbourhoods and **which breeds live where** |
| Ages | Dogs by year of birth and of the first licence, the share of crossbreeds, and birth years by borough |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **Bella is the most popular dog name in the city, but among the dogs born in 2020 it is Luna.** Luna went from 0.2% of the dogs born in 2005 to 1.2% of those born in 2020, Max from 1.1% to 0.5%. The Shih Tzu is the most common breed (24,019, crosses included), ahead of the Yorkshire Terrier and the Poodle. Each borough has its own favourite: the Poodle in Manhattan, the Yorkshire Terrier in the Bronx, the Shih Tzu in Brooklyn, Queens and Staten Island. The French Bulldog rose from 0.7% of the dogs born in 2005 to 2.7% in 2020, the Goldendoodle from nothing to 3.7%, and the share of crossbreeds from 10% to 25%.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `NycDogs.pbip` from this folder (or `NycDogs.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

NYC Dog Licensing Dataset, Department of Health and Mental Hygiene, NYC Open Data (https://data.cityofnewyork.us/Health/NYC-Dog-Licensing-Dataset/nu7n-tubp), 85.8 MB, retrieved on 23 December 2026. Prepared: the yearly lists joined and each dog counted once, breeds and names cleaned, borough and neighbourhood added from the ZIP code.

**Things to keep in mind.** The dogs with a licence in New York City. The city publishes a yearly list of active licences; this report joins the lists of 2016, 2017, 2018, 2022, 2023, 2024 and 2026, 819,323 rows, and counts a dog once. The lists have no number for a dog, so a dog is a unique set of name, sex, year of birth, breed and ZIP code: two dogs that agree in all five are counted as one, and a dog that moved or whose breed was typed in another way is counted twice. The lists of 2019 to 2021 and 2025 are not in the file, and a licence is an owner's duty that many skip, so this is not the number of dogs in the city. The breed is what the owner wrote; spellings of one breed were joined and the sizes of poodles, schnauzers and dachshunds put together; 'crosses included' means that a Labrador and a Labrador cross are both under Labrador Retriever. Shares by breed or name are shares of all dogs in the same group. The neighbourhoods are the 42 areas that the city's health department makes from ZIP codes; the list of ZIP codes was written from memory. Years of birth after 2024 are not complete.

## Measures

`Dogs`, `Different names`, `Different breeds`, `Crossbreeds`, `In the newest list`, `Dogs with the name`, `Share with the name`, `Share of the breed`, `Dogs of the breed` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
