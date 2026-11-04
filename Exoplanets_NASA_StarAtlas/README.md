# Exoplanets: a star atlas

A six-page Power BI report on the **6,451 confirmed planets outside the Solar System** in the NASA Exoplanet Archive, around 4,847 stars. **74.2% of them were found by the transit method and 18.7% by radial velocity**, the median planet is 2.9 times the radius of the Earth, 496 (7.7%) are Earth-size and the nearest, Proxima Cen b, orbits a star 4.2 light years away. 541 planets lie within 100 light years, 70 of them Earth-size.

The look is a picture style, in the manner of illustrated Power BI reports: **aged paper as the whole page**, a hand-lettered title, **ink icons as the page buttons** (a click on an icon opens the page), charts and numbers straight on the paper and **a row of dark tiles to pick a decade of discovery**. All the pictures (the paper, the title, the icons, the small satellite and the dotted orbit) are drawn with Pillow by `pbiart_atlas.py` in the generator folder of [kagap/python_project](https://github.com/kagap/python_project/tree/main/mini_projects/34_pbix_generator); no image was downloaded.

| Page | What it shows |
|---|---|
| Atlas | Five numbers (planets, stars with planets, Earth-size planets, the nearest planet and the median distance in light years), the planets found each year stacked by method (transit, radial velocity and the other methods) and the tiles to pick a decade |
| Methods | Planets by year and method, planets by method, **a ribbon chart of the facilities by decade** and a table comparing the methods (planets, first discovery, median radius and distance) |
| Worlds | Planets by size class and by equilibrium temperature, **a heat table of size class by orbit** and the planets by type of star |
| Neighbours | **A table of the nearest planets** (within 500 light years), the planets by distance band and by the number of planets in the system |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **the discoveries came in waves**. The first planets were found in 1992 around a pulsar (PSR B1257+12), the first by radial velocity in 1995, by transit in 2002 and by microlensing and direct imaging in 2004. The peak year is 2016 with 1,504 planets, when 85% of the planets announced were from the Kepler telescope, ahead of 2014 (872) and 2021 (564); 246 were announced in 2025 and 361 so far in 2026 (to 4 November). Kepler found 43.2% of all the planets and the TESS satellite 15.7%. **Most planets are bigger than the Earth**: 37.9% are Neptune-like (2 to 6 Earth radii), 29.8% Jupiter-like, 18.8% super-Earths and 7.7% Earth-size, and 1,823 have an equilibrium temperature above 1,000 K, while only 13 Earth-size planets are in the temperate band of 200 to 300 K. 41.6% belong to a system of two or more known planets, and the largest system is KOI-351 with eight. The shortest orbit is PSR J1719-1438 b, which circles its star in 0.09 days (about two hours), and the median distance of a planet is 1,138 light years. All of this is what has been found, not what is out there: transits and radial velocities favour large planets close to their stars.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `Exoplanets.pbip` from this folder (or `Exoplanets.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model (one table, 6,451 planets), so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters and Power BI will refuse to read the project if the path to the deepest file is longer.

## Data

NASA Exoplanet Archive, Planetary Systems Composite Parameters table (`pscomppars`), queried through the archive's TAP service (<https://exoplanetarchive.ipac.caltech.edu/TAP>), retrieved on 4 November 2026. NASA data are free to use with the archive acknowledged; its exact citation wording was not re-read when this report was made, so check it before reusing the data.
Preparation, stated on the About page: the 13 columns used, the distance in light years (1 parsec is 3.26156 light years), and the size class, temperature band, distance band, star type, orbit band, system size, facility group, method group and decade added.
**Things to keep in mind.** The discovery year is the year of the paper that announced the planet, and 2026 is the year to 4 November. The equilibrium temperature is a computed value that assumes a planet with no atmosphere and an assumed reflectivity, not a measured temperature, and the temperate band is only a rough guide and not a judgment about life. Many planets lack some values (the equilibrium temperature for 8%, the orbital period for 5% and the radius for 1%) and every median uses only the planets that have a value. The distance is that of the host star, and 28 planets have none. The seven busiest facilities are named and the rest grouped. The picture style needs the pictures in the project's `StaticResources`, which are included.

## Measures

`Stars with planets`, `Earth-size planets`, `Median radius (Earths)`, `Median mass (Earths)`, `Median distance (light years)`, `Nearest planet (light years)`, `Median temperature (K)`, `Temperate planets`, `Multi-planet share`, `Transit share`, `First discovery`, `Shortest orbit (days)` and `Largest radius (Earths)` are defined in the model and listed with their DAX on the About page; the number of planets is a count of rows.
The project was generated with a script and checked in Power BI Desktop 2.158. The tooltips, the Filters pane and the page tabs are in the files but were not clicked through automatically, so try them once after opening.
