# Central African Republic — OpenStreetMap places and cities

The named places and the cities of **Central African Republic** (CF), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 2,121 places in 1 part(s) of this repository
- 4,693 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **20 cities**, **165 towns** and 4,508 smaller settlements, 4,693 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bambari | city | 5.7680 | 20.6756 |
| Bangassou | city | 4.7435 | 22.8233 |
| Bangui | city | 4.3635 | 18.5836 |
| Berbérati | city | 4.2593 | 15.7878 |
| Bimbo | city | 4.3228 | 18.5249 |
| Birao | city | 10.2962 | 22.7810 |
| Bocaranga | city | 6.9959 | 15.6388 |
| Bossangoa | city | 6.4924 | 17.4463 |
| Bouar | city | 5.9354 | 15.5922 |
| Bozoum | city | 6.3147 | 16.3806 |
| Bria | city | 6.5393 | 21.9870 |
| Bégoua | city | 4.4530 | 18.5338 |
| Kaga-Bandoro | city | 6.9993 | 19.1823 |
| Mbaïki | city | 3.8728 | 17.9861 |
| Mobaye | city | 4.3254 | 21.1778 |
| Ndélé | city | 8.4111 | 20.6485 |
| Nola | city | 3.5224 | 16.0536 |
| Obo | city | 5.3941 | 26.4927 |
| Paoua | city | 7.2407 | 16.4325 |
| Sibut | city | 5.7351 | 19.0850 |
| ( Balé-Loko) | town | 3.6620 | 18.0167 |
| ( Bogongo Gaza) | town | 3.7584 | 18.1676 |
| (Lessé) | town | 3.9431 | 18.4644 |
| Abba | town | 5.3314 | 15.1506 |
| Akourousoulba | town | 8.9911 | 20.7304 |
| Akpia | town | 5.4188 | 21.1659 |
| Alindao | town | 5.0421 | 21.2109 |
| Amada-Gaza | town | 4.7737 | 15.1960 |
| Amada-Gaza (Haute-Boumbé) | town | 4.7730 | 15.1961 |
| Baboua | town | 5.8056 | 14.8327 |
| Bagandou (Moboma) | town | 3.7451 | 17.8391 |
| Bakouma | town | 5.6982 | 22.7852 |
| Balego | town | 3.9281 | 16.2371 |
| Bamba | town | 3.7702 | 15.3298 |
| Bambio (Mbaéré) | town | 3.9499 | 16.9577 |
| Bamingui | town | 7.5595 | 20.1773 |
| Bang | town | 7.4764 | 15.5415 |
| Bania | town | 4.0067 | 16.1126 |
| Baoro (Bawi-Tédoa) | town | 5.6946 | 15.9533 |
| Bata | town | 6.3120 | 16.4439 |
| Batangafo | town | 7.3040 | 18.2911 |
| Batibla | town | 5.9355 | 21.1513 |
| Bayanga | town | 2.9124 | 16.2611 |
| Beloko | town | 5.9342 | 14.6060 |
| Betoko | town | 7.5876 | 16.5576 |
| Bilolo | town | 3.4416 | 15.8717 |
| Bimo | town | 4.3189 | 18.3048 |
| Bingué | town | 5.6771 | 15.2485 |
| Boali | town | 4.8093 | 18.1140 |
| Bobangui (Pissa) | town | 4.0537 | 18.1939 |
| Bobanou | town | 5.4783 | 18.3203 |
| Boda | town | 4.3198 | 17.4670 |
| Bodoupoua | town | 5.7046 | 17.6004 |
| Boganangone ( Boutélossi) | town | 4.7387 | 17.2068 |
| Boguila | town | 7.1342 | 16.9128 |
| Bohong | town | 6.4943 | 15.6483 |
| Bondia | town | 6.8902 | 16.5160 |
| Bongangolo | town | 5.5735 | 18.2474 |
| Bossembélé | town | 5.2679 | 17.6432 |
| Bossemptele | town | 5.6813 | 16.6346 |

The other 125 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
