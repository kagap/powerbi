# The power plants of the world

A seven-page Power BI report on the **Global Power Plant Database** of the World Resources Institute (version 1.3.0, June 2021): **34,936 grid-scale power plants in 167 countries**, with their capacity in megawatts, main fuel, location and, for about half of them, the year they were commissioned. A row is one plant.

The look is a substation: **near-black with a caution-tape strip of yellow and black blocks under the header**, hazard yellow and orange, and one colour for each fuel in every chart. The map is drawn from the plants themselves (a dot for every 3-degree cell and fuel on a longitude and latitude scatter), so no map service is involved and it works in Publish to web. A collapsible Filters pane on the right filters by region, fuel, fuel type, size band, era, subregion and country.

| Page | What it shows |
|---|---|
| Map | Five cards (plants, capacity in GW, countries, renewable share, plants of 1,000 MW and over) and **a world map of cells** coloured by fuel and sized by capacity |
| Fuels | Capacity by fuel and by fuel type, **the capacity factor in 2019 by fuel** (plants with reported generation) and the share of each fuel by region |
| Countries | A treemap of capacity by country, a table of the countries (capacity, plants, renewable and fossil share), renewable against fossil share for every country and capacity by subregion |
| Age | Capacity by year of commissioning and fuel, the share of each fuel by era, the average plant size by year and the plants by era (17,489 have no year) |
| Giants | The biggest plants of all, plants by size band, and the plants of 1,000 MW and over by fuel and by country |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **the database holds 5,707 GW, 65% of it fossil**. Coal is 1,966 GW, gas 1,493 GW and hydro 1,053 GW; renewables (hydro, wind, solar, biomass, geothermal and tidal) are 27.2% of the capacity and nuclear 7.1%. China (1,415 GW) and the United States (1,205 GW) hold 46% of it. The biggest plant is the Three Gorges Dam (22,500 MW) and 1,618 plants are of 1,000 MW and over (475 in China, 315 in the United States). For the 9,659 plants with reported generation in 2019 the capacity factor is 88% for nuclear, 43% for coal, 33% for gas and 22% for solar.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `PowerPlants.pbip` from this folder (or `PowerPlants.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 34,936 plants), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

World Resources Institute and data contributors, Global Power Plant Database v1.3.0 (<https://datasets.wri.org/dataset/globalpowerplantdatabase>), released on 2 June 2021, the file `global_power_plant_database.csv` from the zip `global_power_plant_database_v_1_3.zip` (4.2 MB), retrieved on 6 November 2026. The database is published under the Creative Commons Attribution 4.0 licence (CC BY 4.0, as its README says); the citation is Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia and the World Resources Institute, 2019.
Preparation, stated on the About page: the fuel groups, fuel type, size band, commissioning era, location cell and the UN regions (matched by ISO code) were added and the unused columns dropped.
**Things to keep in mind.** The totals are the capacity of the plants in the database, not of the world (it aims at plants of about one megawatt and over and its coverage varies by country), and the data ends in 2021, so newer plants, solar and wind above all, are missing. The fuel is the main fuel of the plant (petcoke counted as oil; the group Other holds geothermal, tidal, waste, storage, cogeneration and plants without a stated fuel). The fuel type is a rule of this report: fossil fuels are coal, gas and oil, renewables are hydro, wind, solar, biomass, geothermal and tidal, and nuclear and other types stand alone. The capacity factor is the reported generation of 2019 divided by the plant running all year at its capacity, worked out only for the 9,659 plants whose generation is in the data (mostly the United States, Europe, Australia and India), so it describes those plants and not the world.

## Measures

`Plants`, `Capacity (GW)`, `Countries`, `Average plant (MW)`, `Largest plant (MW)`, `Renewable share of capacity`, `Fossil share of capacity`, `Cell longitude`, `Cell latitude`, `Capacity factor in 2019`, `Reported generation in 2019 (TWh)`, `Nuclear share of capacity` and `Plants of 1,000 MW and over` are defined, with their DAX, on the About page.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
