# Central African Republic — OpenStreetMap places and cities

The named places and the cities of **Central African Republic** (CF), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 5,773 places in 1 part(s) of this repository
- 4,694 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 125 transport stops and 0 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **20 cities**, **166 towns** and 4,508 smaller settlements, 4,694 rows in all:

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
| Bossongo II | town | 4.2254 | 18.2610 |
| Bossongo-Manoeuvres | town | 4.2085 | 18.2521 |
| Bouansouma | town | 6.7908 | 17.6403 |
| Bouca | town | 6.5086 | 18.2759 |
| Bowaye | town | 7.0148 | 17.5141 |
| Boyabane | town | 6.1280 | 16.4950 |
| Boyo | town | 5.7256 | 21.4853 |
| Budua | town | 4.4729 | 16.3608 |
| Bukoko | town | 3.9029 | 17.9204 |
| Békadili | town | 5.4806 | 16.7907 |
| Békazénan | town | 5.3833 | 16.9368 |
| Bémal | town | 7.5827 | 16.6109 |
| Carnot | town | 4.9416 | 15.8693 |
| Dabizi | town | 4.8171 | 21.3424 |
| Daha | town | 9.2223 | 20.4806 |
| Damara | town | 4.9561 | 18.6977 |
| Dekoa | town | 6.3242 | 19.0755 |
| Dilapoko | town | 4.3638 | 15.0913 |
| Dimbi | town | 4.6227 | 21.7268 |
| Djemah | town | 6.0409 | 25.3141 |
| Doaka | town | 5.9029 | 15.7189 |
| Déde-Mokouba (Haute-Kadéï) | town | 3.9337 | 15.2403 |
| Ezo | town | 5.0857 | 27.4667 |
| Féré | town | 5.3457 | 19.0179 |
| Gadzi (Topia) | town | 4.7812 | 16.7060 |
| Gallo | town | 5.8002 | 15.1701 |
| Gamboula | town | 4.1200 | 15.1362 |
| Gamboula (Basse-Boumbé) | town | 4.1193 | 15.1366 |
| Gari-Gombo | town | 3.9337 | 15.1104 |
| Gaudrot | town | 6.2688 | 14.8180 |
| Gbada | town | 4.9301 | 20.6858 |
| Gisibanda | town | 5.8996 | 19.6317 |
| Gogourtakoro | town | 4.5833 | 16.2705 |
| Goussou | town | 4.9208 | 21.3310 |
| Gouze | town | 7.0664 | 16.3739 |
| Grimari | town | 5.7402 | 20.0581 |
| Guen | town | 4.7932 | 16.6154 |
| Hang-Zoung | town | 7.2155 | 15.7408 |
| Herman-Brousse | town | 6.1013 | 15.5352 |
| Ippy | town | 6.2606 | 21.2000 |
| Kabo | town | 7.6921 | 18.6243 |
| Kaboro | town | 6.9670 | 17.5289 |
| Kassagon | town | 4.6687 | 18.2077 |
| Kemba | town | 4.1347 | 22.4399 |
| Kembé | town | 4.6111 | 21.8803 |
| Kolo | town | 7.2330 | 18.0779 |
| Kongbo | town | 4.7685 | 21.3664 |
| Kouango | town | 4.9941 | 19.9767 |
| Koui | town | 6.9368 | 15.4481 |
| Kounang | town | 7.3172 | 15.7894 |
| Koundé | town | 6.1105 | 14.6363 |
| Kounpo | town | 7.0868 | 16.2734 |
| Linga | town | 5.9747 | 17.4807 |
| Lopo | town | 3.5863 | 16.0814 |
| Léré | town | 6.7611 | 17.4068 |
| Maloum | town | 5.8487 | 21.0637 |
| Mambéllé | town | 3.9334 | 16.6449 |
| Mamvoula | town | 4.2568 | 16.3201 |
| Mann | town | 7.3749 | 15.4865 |
| Markounda | town | 7.6186 | 16.9617 |
| Maya مايا | town | 7.9623 | 17.9222 |
| Mbali | town | 5.0438 | 16.8411 |
| Mbankoé | town | 4.8351 | 17.0116 |
| Mbata | town | 3.6826 | 18.2936 |
| Mbolo | town | 5.5191 | 21.7411 |
| Mbotoga | town | 6.6447 | 15.5613 |
| Mboula | town | 4.4391 | 16.4856 |
| Mbouli | town | 4.9073 | 15.5220 |
| Mbrès | town | 6.6707 | 19.7977 |
| Mingala | town | 5.1011 | 21.8057 |
| Mongoumba | town | 3.6383 | 18.5949 |
| Moyenne Sido | town | 8.2234 | 18.7160 |
| Nana-Bakassa | town | 6.9910 | 17.2763 |
| Nandobo (Haute-Batouri) | town | 4.6634 | 15.7982 |
| Nao | town | 4.5264 | 15.3167 |
| Nassole (Ouakanga) | town | 4.2587 | 15.3785 |
| Ndim | town | 7.2634 | 15.7676 |
| Ndinguiri | town | 4.8851 | 16.3410 |
| Ndogba | town | 4.2812 | 22.4263 |
| Ndomete | town | 6.9056 | 19.1897 |
| Ndu | town | 4.7216 | 22.8112 |
| Ngakobo | town | 5.3232 | 20.7067 |
| Ngaoundaye | town | 7.4764 | 15.6021 |
| Ngodjo | town | 6.3364 | 21.4241 |
| Ngotto (Lobaye) | town | 4.0239 | 17.3357 |
| Niem | town | 6.1921 | 15.2274 |
| Niem-Yéléwa | town | 6.2625 | 15.2557 |
| Noufou | town | 4.5916 | 14.8105 |
| Nzako | town | 6.1291 | 22.8629 |
| Nzoro | town | 7.3667 | 15.7273 |
| Ongo | town | 5.4908 | 19.1306 |
| Ouadda | town | 8.0716 | 22.3962 |
| Ouanda Djallé | town | 8.9007 | 22.8025 |
| Ouango | town | 4.3119 | 22.5524 |
| Pende | town | 7.2237 | 16.2907 |
| Poumayassi | town | 5.7544 | 19.8015 |
| Rafaï | town | 4.9713 | 23.9321 |
| Sabou | town | 7.8767 | 17.7713 |
| Salo | town | 3.1860 | 16.1175 |
| Sam-Ouandja | town | 8.5286 | 23.2512 |
| Sapoua (Basse-Mambéré) | town | 4.1153 | 16.0557 |
| Satema | town | 4.3096 | 21.6852 |
| Senkpa-Mbaéré | town | 4.9089 | 15.7181 |
| Sido | town | 8.2359 | 18.7142 |
| Sosso-Nakombo (Basse-Kadéï) | town | 3.9176 | 15.5012 |
| Taley | town | 6.6735 | 16.3709 |
| Tapourou | town | 4.1501 | 15.6587 |
| Tere | town | 5.7952 | 19.6308 |
| Tiringoulou | town | 9.5587 | 22.1340 |
| Tissi | town | 10.9459 | 22.8439 |
| Vange | town | 4.8790 | 18.0006 |
| vilage minier | town | 4.7253 | 17.5195 |
| Wampo | town | 4.2488 | 16.6989 |
| Wapo (Basse-Batouri) | town | 4.2206 | 15.7407 |
| Willy | town | 6.1304 | 17.2502 |
| Yaloke | town | 5.3165 | 17.1019 |
| Yawa (Boganda) | town | 4.3481 | 17.0945 |
| Yenga | town | 5.9095 | 15.4538 |
| Yombo | town | 4.2561 | 18.4054 |
| Yoro-Samba Bougoulou | town | 5.4225 | 15.9718 |
| Yéléwa | town | 6.4200 | 15.2679 |
| Zondo | town | 4.2965 | 18.2826 |
| Zotoua-Bangarem | town | 5.4362 | 15.6293 |
| Zoulouma | town | 5.3958 | 21.0001 |
| Zémio | town | 5.0248 | 25.1293 |
| أم دافوق | town | 10.4723 | 23.3060 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
