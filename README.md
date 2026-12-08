# Uruguay — OpenStreetMap places and cities

The named places and the cities of **Uruguay** (UY), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 41,953 places in 4 part(s) of this repository
- 2,663 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **48 cities**, **124 towns** and 2,491 smaller settlements, 2,663 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| 18 de Mayo | city | -34.6987 | -56.2159 |
| Artigas | city | -30.3984 | -56.4638 |
| Barros Blancos | city | -34.7520 | -56.0003 |
| Bella Unión | city | -30.2612 | -57.6059 |
| Canelones | city | -34.5242 | -56.2818 |
| Carmelo | city | -33.9968 | -58.2837 |
| Chuy | city | -33.6938 | -53.4561 |
| Ciudad de la Costa | city | -34.8256 | -55.9590 |
| Ciudad del Plata | city | -34.7515 | -56.4206 |
| Colonia del Sacramento | city | -34.4699 | -57.8434 |
| Dolores | city | -33.5301 | -58.2171 |
| Durazno | city | -33.3801 | -56.5225 |
| Florida | city | -34.1014 | -56.2148 |
| Fray Bentos | city | -33.1165 | -58.3131 |
| General Liber Seregni | city | -34.8199 | -56.0080 |
| Juan Lacaze | city | -34.4343 | -57.4380 |
| La Paz | city | -34.7633 | -56.2237 |
| Las Piedras | city | -34.7275 | -56.2165 |
| Libertad | city | -34.6310 | -56.6165 |
| Maldonado | city | -34.9087 | -54.9583 |
| Melo | city | -32.3681 | -54.1697 |
| Mercedes | city | -33.2484 | -58.0299 |
| Minas | city | -34.3774 | -55.2382 |
| Montevideo | city | -34.9059 | -56.1913 |
| Nueva Helvecia | city | -34.2850 | -57.2337 |
| Nueva Palmira | city | -33.8711 | -58.4069 |
| Pando | city | -34.7213 | -55.9594 |
| Parque del Plata | city | -34.7657 | -55.7179 |
| Paso Carrasco | city | -34.8621 | -56.0525 |
| Paso de los Toros | city | -32.8108 | -56.5175 |
| Paysandú | city | -32.3217 | -58.0892 |
| Piriápolis | city | -34.8689 | -55.2724 |
| Progreso | city | -34.6799 | -56.2155 |
| Punta del Este | city | -34.9632 | -54.9440 |
| Rivera | city | -30.9001 | -55.5408 |
| Rocha | city | -34.4808 | -54.3364 |
| Rosario | city | -34.3116 | -57.3513 |
| Río Branco | city | -32.5887 | -53.3781 |
| Salinas | city | -34.7818 | -55.8370 |
| Salto | city | -31.3889 | -57.9609 |
| San Carlos | city | -34.7920 | -54.9207 |
| San José | city | -34.3395 | -56.7140 |
| Santa Lucía | city | -34.4551 | -56.3893 |
| Tacuarembó | city | -31.7110 | -55.9789 |
| Treinta y Tres | city | -33.2316 | -54.3863 |
| Trinidad | city | -33.5174 | -56.8980 |
| Villa Crespo y San Andrés | city | -34.7414 | -56.1087 |
| Young | city | -32.6995 | -57.6342 |
| 18 de Julio | town | -33.6845 | -53.5547 |
| 25 de Agosto | town | -34.4123 | -56.4002 |
| 25 de Mayo | town | -34.1991 | -56.3427 |
| Aceguá | town | -31.8718 | -54.1628 |
| Aguas Corrientes | town | -34.5227 | -56.3941 |
| Aiguá | town | -34.2020 | -54.7672 |
| Alejandro Gallinal | town | -33.8617 | -55.5440 |
| Ansina | town | -31.8781 | -55.4626 |
| Atlántida | town | -34.7744 | -55.7606 |
| Baltasar Brum | town | -30.7202 | -57.3308 |
| Bello Horizonte | town | -34.7718 | -55.6453 |
| Belén | town | -30.7894 | -57.7791 |

The other 112 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
