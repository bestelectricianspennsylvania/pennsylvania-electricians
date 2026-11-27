# Pennsylvania electricians: open ranking data

Open data from [Best Electricians Pennsylvania](https://bestelectricianspennsylvania.com/), an independent directory that ranks electricians in Pennsylvania from public records with one published formula. No company can pay to be listed, ranked or removed.

- **Companies:** 2,792 found in Pennsylvania, 672 ranked statewide, 150 in the family-run ranking
- **Data date:** 2026-11-14 (formula v1.5)
- **Method:** [https://bestelectricianspennsylvania.com/methodology/](https://bestelectricianspennsylvania.com/methodology/)
- **Corrections:** anyone can send one, see [https://bestelectricianspennsylvania.com/corrections/](https://bestelectricianspennsylvania.com/corrections/) or open an issue here

## Files

| File | What it holds |
|---|---|
| [`data/pennsylvania-electricians.csv`](data/pennsylvania-electricians.csv) | One row per company: location, score, points per score part, statewide ranks, Google rating and review count with the date read, link to its page |
| [`data/pennsylvania-electricians.json`](data/pennsylvania-electricians.json) | The detailed records: every score input, county and town ranks, ownership and family-run evidence with sources, claims checked against records |
| [`data/counties.csv`](data/counties.csv) | One row per county: number of ranked electricians, highest-scoring company, link to the county page |

The JSON here leaves out two fields, `people` and `labels`. The complete file is at [https://bestelectricianspennsylvania.com/data/pennsylvania-electricians.json](https://bestelectricianspennsylvania.com/data/pennsylvania-electricians.json), and the field guide is on the [open data page](https://bestelectricianspennsylvania.com/open-data/).

## How the score works

Each ranked company gets a score out of 100 from the same formula: its Google rating adjusted for the number of reviews, the number of reviews, the accuracy of the company's own claims against independent records, years in business, and transparency (website, phone, address, hours). Bonus points for service statements and for ownership are listed separately. The points for each part are in the CSV. The full rules, weights and worked examples are on the [methodology page](https://bestelectricianspennsylvania.com/methodology/).

Pennsylvania has no statewide electrician licence; licensing is by municipality. See the [licensing guide](https://bestelectricianspennsylvania.com/pa/licensing/).

## Top 25 statewide (2026-11-14)

| Rank | Company | Town | County | Score | Google rating | Reviews |
|---:|---|---|---|---:|---:|---:|
| 1 | [Thomas Edison Electric Inc](https://bestelectricianspennsylvania.com/pa/electricians/thomas-edison-electric/) | Newtown | Bucks | 97.7 | 4.88 | 3459 |
| 2 | [New London Electric, Inc.](https://bestelectricianspennsylvania.com/pa/electricians/new-london-electric/) | West Grove | Chester | 97.2 | 5.0 | 846 |
| 3 | [Wes Carver Electric](https://bestelectricianspennsylvania.com/pa/electricians/wes-carver-electric/) | Lansdale | Montgomery | 96.3 | 4.91 | 1857 |
| 4 | [Iddings Electric Inc](https://bestelectricianspennsylvania.com/pa/electricians/iddings-electric/) | New Holland | Lancaster | 96.2 | 4.91 | 310 |
| 5 | [Electrical Plus](https://bestelectricianspennsylvania.com/pa/electricians/electrical-plus/) | West Chester | Chester | 95.3 | 4.9 | 826 |
| 6 | [Married2Electric](https://bestelectricianspennsylvania.com/pa/electricians/married2electric/) | Pottstown | Montgomery | 94.8 | 5.0 | 1087 |
| 7 | [JDV Electric](https://bestelectricianspennsylvania.com/pa/electricians/jdv-electric/) | Lansdowne | Delaware | 94.6 | 4.92 | 1175 |
| 8 | [Linc Electric Inc.](https://bestelectricianspennsylvania.com/pa/electricians/linc-electric/) | Philadelphia | Philadelphia | 93.3 | 4.9 | 362 |
| 9 | [Estevez Electric LLC](https://bestelectricianspennsylvania.com/pa/electricians/estevez-electric/) | Catasauqua | Lehigh | 92.9 | 5.0 | 584 |
| 10 | [GenPro Power Systems](https://bestelectricianspennsylvania.com/pa/electricians/genpro-power-systems/) | Quakertown | Bucks | 92.8 | 5.0 | 228 |
| 11 | [West Bradford Electrical Contractors, LLC](https://bestelectricianspennsylvania.com/pa/electricians/west-bradford-electrical-contractors/) | West Bradford Township | Chester | 92.0 | 4.9 | 217 |
| 12 | [King Electric](https://bestelectricianspennsylvania.com/pa/electricians/king-electric/) | West View | Allegheny | 91.4 | 4.9 | 371 |
| 13 | [Brandon Electric, Inc.](https://bestelectricianspennsylvania.com/pa/electricians/brandon-electric/) | Southampton | Bucks | 91.4 | 4.9 | 173 |
| 14 | [Weinstein Electric](https://bestelectricianspennsylvania.com/pa/electricians/weinstein-electric/) | Media | Delaware | 91.1 | 5.0 | 102 |
| 15 | [Shalkham Electric & Construction Co.](https://bestelectricianspennsylvania.com/pa/electricians/shalkham-electric-construction/) | Erie | Erie | 90.3 | 4.9 | 261 |
| 16 | [Quality Electric Inc.](https://bestelectricianspennsylvania.com/pa/electricians/quality-electric/) | Swoyersville | Luzerne | 90.1 | 4.8 | 449 |
| 17 | [Capricorn Electric](https://bestelectricianspennsylvania.com/pa/electricians/capricorn-electric/) | Feasterville-Trevose | Bucks | 90.1 | 4.9 | 327 |
| 18 | [Edinson Electrical Solutions](https://bestelectricianspennsylvania.com/pa/electricians/edinson-electrical-solutions/) | Allentown | Lehigh | 90.0 | 5.0 | 373 |
| 19 | [Fused Electric, LLC](https://bestelectricianspennsylvania.com/pa/electricians/fused-electric/) | Emmaus | Lehigh | 90.0 | 5.0 | 185 |
| 20 | [Parme Electric LLC](https://bestelectricianspennsylvania.com/pa/electricians/parme-electric/) | Coraopolis | Allegheny | 89.7 | 4.9 | 191 |
| 21 | [A Hare Above Electric Inc.](https://bestelectricianspennsylvania.com/pa/electricians/a-hare-above-electric/) | Glenville | York | 89.6 | 5.0 | 70 |
| 22 | [Muscatello Electrical](https://bestelectricianspennsylvania.com/pa/electricians/muscatello-electrical/) | Havertown | Delaware | 89.5 | 5.0 | 338 |
| 23 | [Hagens Electric, Inc.](https://bestelectricianspennsylvania.com/pa/electricians/hagens-electric/) | York | York | 89.5 | 5.0 | 87 |
| 24 | [Marsala Electric](https://bestelectricianspennsylvania.com/pa/electricians/marsala-electric/) | Norristown | Montgomery | 89.2 | 4.9 | 117 |
| 25 | [Hogue Electric Services Inc](https://bestelectricianspennsylvania.com/pa/electricians/hogue-electric-services/) | Valencia | Butler | 88.8 | 4.9 | 479 |

Full ranking: [https://bestelectricianspennsylvania.com/pa/electricians/](https://bestelectricianspennsylvania.com/pa/electricians/)

## Top 10 family-run (2026-11-14)

| Rank | Company | Town | County | Score | Google rating | Reviews |
|---:|---|---|---|---:|---:|---:|
| 1 | [Thomas Edison Electric Inc](https://bestelectricianspennsylvania.com/pa/electricians/thomas-edison-electric/) | Newtown | Bucks | 97.7 | 4.88 | 3459 |
| 2 | [New London Electric, Inc.](https://bestelectricianspennsylvania.com/pa/electricians/new-london-electric/) | West Grove | Chester | 97.2 | 5.0 | 846 |
| 3 | [Wes Carver Electric](https://bestelectricianspennsylvania.com/pa/electricians/wes-carver-electric/) | Lansdale | Montgomery | 96.3 | 4.91 | 1857 |
| 4 | [Iddings Electric Inc](https://bestelectricianspennsylvania.com/pa/electricians/iddings-electric/) | New Holland | Lancaster | 96.2 | 4.91 | 310 |
| 5 | [Married2Electric](https://bestelectricianspennsylvania.com/pa/electricians/married2electric/) | Pottstown | Montgomery | 94.8 | 5.0 | 1087 |
| 6 | [JDV Electric](https://bestelectricianspennsylvania.com/pa/electricians/jdv-electric/) | Lansdowne | Delaware | 94.6 | 4.92 | 1175 |
| 7 | [Linc Electric Inc.](https://bestelectricianspennsylvania.com/pa/electricians/linc-electric/) | Philadelphia | Philadelphia | 93.3 | 4.9 | 362 |
| 8 | [Estevez Electric LLC](https://bestelectricianspennsylvania.com/pa/electricians/estevez-electric/) | Catasauqua | Lehigh | 92.9 | 5.0 | 584 |
| 9 | [GenPro Power Systems](https://bestelectricianspennsylvania.com/pa/electricians/genpro-power-systems/) | Quakertown | Bucks | 92.8 | 5.0 | 228 |
| 10 | [West Bradford Electrical Contractors, LLC](https://bestelectricianspennsylvania.com/pa/electricians/west-bradford-electrical-contractors/) | West Bradford Township | Chester | 92.0 | 4.9 | 217 |

The family-run list on one page: [bestelectricianpennsylvania.com](https://bestelectricianpennsylvania.com/)

## By county

| County | Ranked electricians | Highest score | County page |
|---|---:|---|---|
| Adams | 25 | Thomas Edison Electric Inc (97.7) | [Adams County electricians](https://bestelectricianspennsylvania.com/pa/county/adams/) |
| Allegheny | 83 | King Electric (91.4) | [Allegheny County electricians](https://bestelectricianspennsylvania.com/pa/county/allegheny/) |
| Armstrong | 20 | Thomas Edison Electric Inc (97.7) | [Armstrong County electricians](https://bestelectricianspennsylvania.com/pa/county/armstrong/) |
| Beaver | 21 | Parme Electric LLC (89.7) | [Beaver County electricians](https://bestelectricianspennsylvania.com/pa/county/beaver/) |
| Bedford | 20 | Thomas Edison Electric Inc (97.7) | [Bedford County electricians](https://bestelectricianspennsylvania.com/pa/county/bedford/) |
| Berks | 66 | Thomas Edison Electric Inc (97.7) | [Berks County electricians](https://bestelectricianspennsylvania.com/pa/county/berks/) |
| Blair | 20 | Dodson Electrical & Mech (84.9) | [Blair County electricians](https://bestelectricianspennsylvania.com/pa/county/blair/) |
| Bradford | 20 | Thomas Edison Electric Inc (97.7) | [Bradford County electricians](https://bestelectricianspennsylvania.com/pa/county/bradford/) |
| Bucks | 144 | Thomas Edison Electric Inc (97.7) | [Bucks County electricians](https://bestelectricianspennsylvania.com/pa/county/bucks/) |
| Butler | 27 | Hogue Electric Services Inc (88.8) | [Butler County electricians](https://bestelectricianspennsylvania.com/pa/county/butler/) |
| Cambria | 20 | Thomas Edison Electric Inc (97.7) | [Cambria County electricians](https://bestelectricianspennsylvania.com/pa/county/cambria/) |
| Cameron | 5 | Electric Workz LLC (71.0) | [Cameron County electricians](https://bestelectricianspennsylvania.com/pa/county/cameron/) |
| Carbon | 26 | Thomas Edison Electric Inc (97.7) | [Carbon County electricians](https://bestelectricianspennsylvania.com/pa/county/carbon/) |
| Centre | 20 | J&N Electric, LLC (87.3) | [Centre County electricians](https://bestelectricianspennsylvania.com/pa/county/centre/) |
| Chester | 131 | Thomas Edison Electric Inc (97.7) | [Chester County electricians](https://bestelectricianspennsylvania.com/pa/county/chester/) |
| Clarion | 20 | Voytex Electrical (84.6) | [Clarion County electricians](https://bestelectricianspennsylvania.com/pa/county/clarion/) |
| Clearfield | 20 | Thomas Edison Electric Inc (97.7) | [Clearfield County electricians](https://bestelectricianspennsylvania.com/pa/county/clearfield/) |
| Clinton | 20 | Thomas Edison Electric Inc (97.7) | [Clinton County electricians](https://bestelectricianspennsylvania.com/pa/county/clinton/) |
| Columbia | 20 | Thomas Edison Electric Inc (97.7) | [Columbia County electricians](https://bestelectricianspennsylvania.com/pa/county/columbia/) |
| Crawford | 20 | Shalkham Electric & Construction Co. (90.3) | [Crawford County electricians](https://bestelectricianspennsylvania.com/pa/county/crawford/) |
| Cumberland | 28 | Thomas Edison Electric Inc (97.7) | [Cumberland County electricians](https://bestelectricianspennsylvania.com/pa/county/cumberland/) |
| Dauphin | 32 | Thomas Edison Electric Inc (97.7) | [Dauphin County electricians](https://bestelectricianspennsylvania.com/pa/county/dauphin/) |
| Delaware | 134 | Thomas Edison Electric Inc (97.7) | [Delaware County electricians](https://bestelectricianspennsylvania.com/pa/county/delaware/) |
| Elk | 10 | VT Power & Lighting (74.4) | [Elk County electricians](https://bestelectricianspennsylvania.com/pa/county/elk/) |
| Erie | 20 | Shalkham Electric & Construction Co. (90.3) | [Erie County electricians](https://bestelectricianspennsylvania.com/pa/county/erie/) |
| Fayette | 20 | Renaissance Electric & Power Systems (87.6) | [Fayette County electricians](https://bestelectricianspennsylvania.com/pa/county/fayette/) |
| Forest | 9 | Snyder Electric (82.1) | [Forest County electricians](https://bestelectricianspennsylvania.com/pa/county/forest/) |
| Franklin | 20 | Thomas Edison Electric Inc (97.7) | [Franklin County electricians](https://bestelectricianspennsylvania.com/pa/county/franklin/) |
| Fulton | 20 | Thomas Edison Electric Inc (97.7) | [Fulton County electricians](https://bestelectricianspennsylvania.com/pa/county/fulton/) |
| Greene | 20 | Pellegrini Electric, Inc. (83.7) | [Greene County electricians](https://bestelectricianspennsylvania.com/pa/county/greene/) |
| Huntingdon | 20 | Thomas Edison Electric Inc (97.7) | [Huntingdon County electricians](https://bestelectricianspennsylvania.com/pa/county/huntingdon/) |
| Indiana | 20 | Thomas Edison Electric Inc (97.7) | [Indiana County electricians](https://bestelectricianspennsylvania.com/pa/county/indiana/) |
| Jefferson | 20 | Thomas Edison Electric Inc (97.7) | [Jefferson County electricians](https://bestelectricianspennsylvania.com/pa/county/jefferson/) |
| Juniata | 20 | Thomas Edison Electric Inc (97.7) | [Juniata County electricians](https://bestelectricianspennsylvania.com/pa/county/juniata/) |
| Lackawanna | 30 | Thomas Edison Electric Inc (97.7) | [Lackawanna County electricians](https://bestelectricianspennsylvania.com/pa/county/lackawanna/) |
| Lancaster | 65 | Thomas Edison Electric Inc (97.7) | [Lancaster County electricians](https://bestelectricianspennsylvania.com/pa/county/lancaster/) |
| Lawrence | 20 | Northern Electrical, LLC (85.8) | [Lawrence County electricians](https://bestelectricianspennsylvania.com/pa/county/lawrence/) |
| Lebanon | 31 | Thomas Edison Electric Inc (97.7) | [Lebanon County electricians](https://bestelectricianspennsylvania.com/pa/county/lebanon/) |
| Lehigh | 54 | Thomas Edison Electric Inc (97.7) | [Lehigh County electricians](https://bestelectricianspennsylvania.com/pa/county/lehigh/) |
| Luzerne | 35 | Thomas Edison Electric Inc (97.7) | [Luzerne County electricians](https://bestelectricianspennsylvania.com/pa/county/luzerne/) |
| Lycoming | 20 | Thomas Edison Electric Inc (97.7) | [Lycoming County electricians](https://bestelectricianspennsylvania.com/pa/county/lycoming/) |
| McKean | 6 | VT Power & Lighting (74.4) | [McKean County electricians](https://bestelectricianspennsylvania.com/pa/county/mckean/) |
| Mercer | 20 | Snyder Electric (82.1) | [Mercer County electricians](https://bestelectricianspennsylvania.com/pa/county/mercer/) |
| Mifflin | 20 | Thomas Edison Electric Inc (97.7) | [Mifflin County electricians](https://bestelectricianspennsylvania.com/pa/county/mifflin/) |
| Monroe | 27 | Thomas Edison Electric Inc (97.7) | [Monroe County electricians](https://bestelectricianspennsylvania.com/pa/county/monroe/) |
| Montgomery | 221 | Thomas Edison Electric Inc (97.7) | [Montgomery County electricians](https://bestelectricianspennsylvania.com/pa/county/montgomery/) |
| Montour | 20 | Thomas Edison Electric Inc (97.7) | [Montour County electricians](https://bestelectricianspennsylvania.com/pa/county/montour/) |
| Northampton | 52 | Thomas Edison Electric Inc (97.7) | [Northampton County electricians](https://bestelectricianspennsylvania.com/pa/county/northampton/) |
| Northumberland | 20 | Thomas Edison Electric Inc (97.7) | [Northumberland County electricians](https://bestelectricianspennsylvania.com/pa/county/northumberland/) |
| Perry | 20 | Thomas Edison Electric Inc (97.7) | [Perry County electricians](https://bestelectricianspennsylvania.com/pa/county/perry/) |
| Philadelphia | 109 | Thomas Edison Electric Inc (97.7) | [Philadelphia County electricians](https://bestelectricianspennsylvania.com/pa/county/philadelphia/) |
| Pike | 20 | Thomas Edison Electric Inc (97.7) | [Pike County electricians](https://bestelectricianspennsylvania.com/pa/county/pike/) |
| Potter | 9 | Thomas Edison Electric Inc (97.7) | [Potter County electricians](https://bestelectricianspennsylvania.com/pa/county/potter/) |
| Schuylkill | 24 | Thomas Edison Electric Inc (97.7) | [Schuylkill County electricians](https://bestelectricianspennsylvania.com/pa/county/schuylkill/) |
| Snyder | 20 | Thomas Edison Electric Inc (97.7) | [Snyder County electricians](https://bestelectricianspennsylvania.com/pa/county/snyder/) |
| Somerset | 20 | Dodson Electrical & Mech (84.9) | [Somerset County electricians](https://bestelectricianspennsylvania.com/pa/county/somerset/) |
| Sullivan | 20 | Thomas Edison Electric Inc (97.7) | [Sullivan County electricians](https://bestelectricianspennsylvania.com/pa/county/sullivan/) |
| Susquehanna | 20 | Thomas Edison Electric Inc (97.7) | [Susquehanna County electricians](https://bestelectricianspennsylvania.com/pa/county/susquehanna/) |
| Tioga | 20 | Thomas Edison Electric Inc (97.7) | [Tioga County electricians](https://bestelectricianspennsylvania.com/pa/county/tioga/) |
| Union | 20 | Thomas Edison Electric Inc (97.7) | [Union County electricians](https://bestelectricianspennsylvania.com/pa/county/union/) |
| Venango | 20 | Snyder Electric (82.1) | [Venango County electricians](https://bestelectricianspennsylvania.com/pa/county/venango/) |
| Warren | 20 | Shalkham Electric & Construction Co. (90.3) | [Warren County electricians](https://bestelectricianspennsylvania.com/pa/county/warren/) |
| Washington | 39 | Parme Electric LLC (89.7) | [Washington County electricians](https://bestelectricianspennsylvania.com/pa/county/washington/) |
| Wayne | 20 | Thomas Edison Electric Inc (97.7) | [Wayne County electricians](https://bestelectricianspennsylvania.com/pa/county/wayne/) |
| Westmoreland | 48 | Renaissance Electric & Power Systems (87.6) | [Westmoreland County electricians](https://bestelectricianspennsylvania.com/pa/county/westmoreland/) |
| Wyoming | 20 | Thomas Edison Electric Inc (97.7) | [Wyoming County electricians](https://bestelectricianspennsylvania.com/pa/county/wyoming/) |
| York | 59 | Thomas Edison Electric Inc (97.7) | [York County electricians](https://bestelectricianspennsylvania.com/pa/county/york/) |

## Using the data

You may quote and cite scores and ranks with a link to the page or to this repository. Do not present the scores as your own or alter them. Full terms: [https://bestelectricianspennsylvania.com/terms/](https://bestelectricianspennsylvania.com/terms/).

Ratings are from Google, each with the date it was read and a link to its Google listing, and remain subject to Google's terms. Company names are trademarks of their owners and are used only to identify the companies listed.

## Contact

support@bestelectricianspennsylvania.com
