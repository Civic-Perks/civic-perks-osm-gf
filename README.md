# French Guiana — OpenStreetMap places and cities

The named places and the cities of **French Guiana** (GF), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 12,728 places in 2 part(s) of this repository
- 1,221 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 676 transport stops and 35 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **13 towns** and 1,207 smaller settlements, 1,221 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Cayenne | city | 4.9371 | -52.3259 |
| Albina | town | 5.4985 | -54.0575 |
| Apatou | town | 5.1554 | -54.3425 |
| Camopi | town | 3.1660 | -52.3340 |
| Kourou | town | 5.1580 | -52.6424 |
| Macouria | town | 5.0130 | -52.4745 |
| Mana | town | 5.6687 | -53.7786 |
| Maripasoula | town | 3.6420 | -54.0299 |
| Matoury | town | 4.8497 | -52.3269 |
| Oiapoque | town | 3.8432 | -51.8351 |
| Remire-Montjoly | town | 4.9051 | -52.2772 |
| Ricardo | town | 3.6482 | -54.0093 |
| Saint-Laurent-du-Maroni | town | 5.4972 | -54.0299 |
| Saül | town | 3.6226 | -53.2109 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
