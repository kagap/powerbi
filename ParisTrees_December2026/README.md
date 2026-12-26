# The trees of Paris

A seven-page Power BI report on the 220,281 trees looked after by the city of Paris: a map of the city drawn from its trees, species, districts, size and the remarkable ones.

The look is **a cut-paper collage: big leaves in cobalt, green, coral, black and lemon on white, with the pages as small leaves on a twig**. The charts are native Power BI visuals; the background is one picture for each page. A collapsible Filters pane on the right filters every page.

| Page | What it shows |
|---|---|
| Paris | **The map of Paris made of its trees**: a dot for each block of about 200 metres, coloured by its most common kind |
| Kinds | Five leaves whose area is the number of trees, and the 13 most common kinds |
| Districts | The share of planes and of horse chestnuts in each of the 20 districts |
| Height | The average height of all kinds with over 2,000 trees, and the trees by height |
| Giants | The trees the city calls remarkable, by girth, with the thickest trunk drawn next to a person |
| Details | The underlying rows |
| About | The data source, the preparation, the measures with their DAX, and how to use the report |

What the data says: **One tree in five is a plane.** There are 42,564 planes, 24,770 horse chestnuts and 23,085 limes among the 220,281 trees. The plane makes up 46% of the trees in the 7th district, 43% in the 6th and 10% in the 20th. Planes are also the tallest of the common kinds, 13.8 metres on average against 10.0 for all trees. Half of the trees stand along streets and a quarter in parks and gardens. 181 trees are called remarkable, 44 of them planes; the thickest is a plane in the Buttes Chaumont, 7.4 metres around. Trees in private courtyards and state gardens are not in the register.

## Open it

This is a Power BI project (PBIP, text files), so it opens in **Power BI Desktop** (recent version):

1. Open `ParisTrees.pbip` from this folder (or `ParisTrees.Report/definition.pbir`).
2. Click **Refresh now** in the banner. The data is stored inside the model, so there is nothing else to download and no file path to change.
3. To get a single file or to publish, use **File > Save as** (`.pbix`) or **Publish**. Before publishing, click the first tab: the published report opens on the page that was active.

Keep the folder path short: Windows stops at 260 characters.

## Data

Les arbres, Ville de Paris, Direction des Espaces Verts et de l'Environnement (https://opendata.paris.fr/explore/dataset/les-arbres), Open Database License (ODbL), 13.6 MB, retrieved on 23 December 2026. Contains information from this database, which is made available under the ODbL; the derived table in this report is offered under the same licence. Prepared: trees grouped by species, place, size and block, English names added.

**Things to keep in mind.** The register of trees looked after by the city of Paris on 18 December 2026: 220,281 trees with species, height, girth and position. It holds the trees of streets, city parks, cemeteries, schools and the ring road. Trees in private courtyards, in state gardens such as the Tuileries or the Luxembourg, and most of the forest of the two woods are not in it, so an empty place on the map does not have to be a place without trees. Three areas outside the city limits (Seine-Saint-Denis, Val-de-Marne and Hauts-de-Seine) are there because Paris has cemeteries and other land in them; the map shows the city and leaves most of them out. A height or girth of 0 means that nobody measured it and is left out of the averages, as are three heights over 45 metres and one girth over 8 metres, which look like typing errors. A dot on the map is a block of about 200 by 200 metres with the colour of its most common kind of tree. The English names of the trees go by the genus.

## Measures

`Trees`, `Different species`, `Share of plane trees`, `Average height (m)`, `Average girth (cm)`, `Remarkable trees`, `Share of the kind`, `Latitude`, `Longitude`, `Tallest (m)`, `Widest girth (cm)`, `Trees of the kind`, `Share of horse chestnuts` are defined, with their DAX, on the About page.

The project was generated with a script and every page was checked in Power BI Desktop. The tooltips, the Filters pane and the page tabs were not clicked through automatically, so try them once after opening.
