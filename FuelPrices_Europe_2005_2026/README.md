# Fuel prices in Europe, 2005 to 2026

A seven-page Power BI report on the weekly prices of petrol, diesel, LPG and heating oil in the EU from the Weekly Oil Bulletin, January 2005 to December 2026: prices now, fuel against tax, Poland and its neighbours, and the shocks.

The look is **a petrol station: a price totem with lit digits taken from the data, the pages under it and an orange canopy**. The charts are native Power BI visuals; the header is one picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Prices | Five cards, the EU average since 2005 and petrol by country now |
| Taxes | **What is fuel and what is tax in a litre of petrol**, and the share of tax by fuel and year |
| Poland | Petrol in Poland and its neighbours, and Poland against the EU average by year |
| Shocks | Diesel split into fuel and tax, the change in a year and **a heat table of country by year** |
| Fuels | Diesel, LPG and heating oil by country, and the prices before tax |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **In the week of 14 December 2026 Poland has the cheapest petrol in the EU**: 1.30 euros a litre against an average of 1.74 and 2.08 in the Netherlands. The fuel itself costs nearly the same (0.86 before tax in Poland, 0.88 on average); the difference is the tax, 34% of the price in Poland, the lowest share in the EU, and 49% on average. The EU averages of petrol (2.10) and diesel (2.24) reached their highest of the whole period on 28 September 2026, above 2022. Diesel costs 23% more than a year ago on average and 4% more in Poland.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `FuelPrices.pbip` from this folder (or `FuelPrices.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

European Commission, Weekly Oil Bulletin, price history since 2005 (https://energy.ec.europa.eu/data-and-analysis/weekly-oil-bulletin_en, Weekly_Oil_Bulletin_Prices_History_maticni_4web.xlsx, 4.5 MB), retrieved on 23 December 2026. Reproduction is authorised provided the source is acknowledged. © European Commission. Prepared: the wide sheets turned into one row for each week, country and fuel, prices divided by 1,000 to euros a litre, the tax calculated, the fuel oils for industry left out.

**Things to keep in mind.** The weekly prices of petrol 95, diesel, LPG and heating oil in the countries of the European Union, with and without tax, from January 2005 to 14 December 2026: 116,579 prices in euros a litre. The member states report the price that is charged most often, so the numbers are averages of a country and not of a station. The Commission converts the prices of countries outside the euro area at the exchange rate of the week, so a price in Poland also moves with the zloty. The EU average is the Commission's own, weighted by consumption and made of the members of the time (the United Kingdom reports until 2020). Now means the week of 14 December 2026, and the change in a year compares it with the week of 15 December 2025. The tax is the price at the pump minus the price before tax (VAT, excise duty and other charges). Not every country reports every fuel. Countries differ in the quality of fuel and the way they collect prices, and a few weeks in the file look like typing errors (heating oil in Romania in June 2023); they are left as published. A tank is 50 litres of petrol 95 in Poland.

## Measures

`EU petrol 95 (€/l)`, `EU diesel (€/l)`, `Poland petrol 95 (€/l)`, `Poland diesel (€/l)`, `A 50-litre tank in Poland (€)`, `Price at the pump (€/l)`, `Before tax (€/l)`, `Tax (€/l)`, `Price now (€/l)`, `Change in a year`, `Highest price (€/l)`, `Fuel now (€/l)`, `Tax now (€/l)`, `Tax share now`, `Poland minus EU (€/l)`, `Tax share` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
