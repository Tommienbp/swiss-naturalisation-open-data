# Swiss Naturalisation Open Data (2027)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24951348.svg)](https://doi.org/10.5281/zenodo.24951348)

Structured, source-verified open dataset covering **all 26 Swiss cantons**, the **50 largest Swiss municipalities (BFS registry)**, **official BFS STATPOP 2021-2025 naturalisation totals**, the **28 February 2027 Popular Initiative ("Demokratie-Initiative", Art. 38 BV)**, **Swiss CEFR language requirements (C-Permit vs ordinary naturalisation)**, and **federal statutory rights and key court rulings** for Swiss naturalisation (citizenship) in 2027.

- **Permanent Academic DOI (Zenodo / CERN):** [10.5281/zenodo.24951348](https://doi.org/10.5281/zenodo.24951348) (all versions, resolves to latest) · [10.5281/zenodo.24951349](https://doi.org/10.5281/zenodo.24951349) (v2027.1.1 archive)
- **GitHub Public Repository:** [https://github.com/Tommienbp/swiss-naturalisation-open-data](https://github.com/Tommienbp/swiss-naturalisation-open-data)
- **Kaggle Public Mirror:** [https://www.kaggle.com/datasets/emphanic/swiss-naturalisation-open-data-2027](https://www.kaggle.com/datasets/emphanic/swiss-naturalisation-open-data-2027)
- **Canonical upstream & live web edition:** [https://www.passklar.ch/data/](https://www.passklar.ch/data/) (interactive Atlas: [https://www.passklar.ch/atlas-2027/](https://www.passklar.ch/atlas-2027/))
- **Publisher & Maintainer:** Emphanic (Passklar), Appenzell, Switzerland · [info@passklar.ch](mailto:info@passklar.ch)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Last verified export:** 2026-12-07 (Version 2027.1.2)
- **Independence disclaimer:** Independent educational open dataset compiled from public Swiss federal, cantonal, and municipal sources by Emphanic (Passklar). Not affiliated with the Swiss Confederation, any canton, or any municipality. Informational summary only; official naturalisation decisions always rest with the municipality, canton, and SEM.

## Dataset Files

| File | Format | Records | Description |
|---|---|---:|---|
| `cantons-2027.json` / `cantons-2027.csv` | JSON, CSV | 26 | All 26 Swiss cantons: residence years (Art. 18 BüG), written test vs interview format, CEFR spoken/written bar (fide vs B2), federal/canton/municipal fee ranges, official `.ch` URLs, and check dates |
| `municipalities-top50-2027.json` / `municipalities-top50-2027.csv` | JSON, CSV | 50 | Top 50 Swiss municipalities from the BFS Amtliches Gemeindeverzeichnis with BFS number, canton, district, local legislative body, official `.ch` URL, and Passklar guide URLs |
| `citizenship-rights-rulings.json` / `citizenship-rights-rulings.csv` | JSON, CSV | 16 | Structured Swiss Federal Supreme Court rulings (`BGE 146 I 49`, `BGer 1D_3/2026`), cantonal administrative court decisions, and federal statutory rights (`BüG Art. 9/11/12/16/18/33/35`, `BüV Art. 2/6/7`) |
| `CITATION.cff` | CFF 1.2.0 | 1 | Academic citation metadata for GitHub and automatic Zenodo DOI minting |
| `datapackage.json` | Frictionless | 6 resources | Standard tabular data package descriptor for HuggingFace, Open Data portals, and Python/R loaders |
| `dataset-metadata.json` | Kaggle CLI | 1 | Public Kaggle dataset metadata |
| `wikidata-draft.json` | JSON | 1 | Structured reference facts and external IDs for Wikidata entity verification |

## Key Federal Baseline (SEM / BüG / BüV)

- **Residence:** Permit C at filing plus **10 years in Switzerland** (including 3 of the last 5 years); years between age 8 and 18 count double with a mandatory minimum of **6 actual calendar years** (BüG Art. 9). Permits B and C count in full, Permit F counts half, Permits L and N do not count (BüG Art. 33).
- **Cantonal residence:** **2 to 5 years** depending on canton (BüG Art. 18).
- **Knowledge check across 26 cantons:** **12 cantons** run a written knowledge test, **11 cantons** assess civic knowledge during the oral interview, and **3 cantons** delegate verification to the municipality.
- **Language floor:** **B1 spoken, A2 written** in a national language (BüV Art. 6; speaking Swiss-German dialect is never legally required). **4 cantons (NW, SZ, TG, ZG)** require **B2 spoken and B1 written**, exceeding the `fide` ceiling of B1.
- **Federal fee:** CHF 100 (married couple CHF 150, minor alone CHF 50). Cantonal and municipal fees are added on top under the cost-covering rule (BüG Art. 35).

---

## Table 1: 26-Canton Master Matrix (2027)

| Code | Canton | Lang | Residence | Knowledge Check | CEFR Spoken/Written | Est. Adult Fee (incl. CHF 100 federal) | Checked | Source |
|---|---|---|---:|---|---|---|---|---|
| ZH | [Zurich](https://www.passklar.ch/en/canton/zurich/) | DE | 2 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 1000 to 1200 | 2026-11-10 | [Official](https://www.zh.ch/de/migration-integration/einbuergerung/grundkenntnistest.html) |
| BE | [Bern](https://www.passklar.ch/en/canton/bern/) | DE/FR | 2 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 1900 to 2800 | 2026-11-10 | [Official](https://www.einbuergerung.sid.be.ch/content/dam/einbuergerung_sid/dokumente/de/einbuergerungstest-de.pdf) |
| LU | [Lucerne](https://www.passklar.ch/en/canton/lucerne/) | DE | 3 yrs | Questions in interview | B1/A2 (fide ok) | CHF 950 to 2450 | 2026-11-10 | [Official](https://www.neuenkirch.ch/public/upload/assets/2933/Ordentliche%20Einb%C3%BCrgerung%20ausl%C3%A4ndische%20Staatsangeh%C3%B6rige%20Leitfaden%20Einb%C3%BCrgerungsgespr%C3%A4ch.pdf) |
| UR | [Uri](https://www.passklar.ch/en/canton/uri/) | DE | 5 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 1100 to 3100 | 2026-11-14 | [Official](https://www.ur.ch/_doc/455587) |
| SZ | [Schwyz](https://www.passklar.ch/en/canton/schwyz/) | DE | 5 yrs | Checked by municipality | B2/B1 (no fide) | CHF 1000 to 3000 | 2026-11-10 | [Official](https://sz.ch/public/upload/assets/30288/I_Einbuergerung_SZ.pdf?fp=1) |
| OW | [Obwalden](https://www.passklar.ch/en/canton/obwalden/) | DE | 5 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 2300 | 2026-11-10 | [Official](https://weiterbildung.bwz-ow.ch/kurse/staatsbuergerliche-grundkenntnisse-26) |
| NW | [Nidwalden](https://www.passklar.ch/en/canton/nidwalden/) | DE | 5 yrs | Questions in interview | B2/B1 (no fide) | CHF 2500 to 3200 | 2026-11-10 | [Official](https://www.nw.ch/_docn/193649/NW-507737-v1-EBO_Merkblatt_Abklarungs-_und_Einburgerungsgesprach_vor_GemeindeApril_2019.PDF) |
| GL | [Glarus](https://www.passklar.ch/en/canton/glarus/) | DE | 5 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 1450 to 3200 | 2026-11-14 | [Official](https://www.kbsglarus.ch/weiterbildung/einbuergerung/vorbereitungskurse-einbuergerung/vorbereitungskurs_einbuergerung) |
| ZG | [Zug](https://www.passklar.ch/en/canton/zug/) | DE | 5 yrs | Questions in interview | B2/B1 (no fide) | CHF 2700 | 2026-11-10 | [Official](https://zg.ch/de/migration-integration/einbuergerung/ordentliche-einbuergerung) |
| FR | [Fribourg](https://www.passklar.ch/en/canton/fribourg/) | FR/DE | 3 yrs | Questions in interview | B1/A2 (fide ok) | CHF 900 to 3150 | 2026-11-10 | [Official](https://www.fr.ch/vie-quotidienne/permis-de-sejour-et-naturalisation/documentation-pour-preparer-sa-naturalisation) |
| SO | [Solothurn](https://www.passklar.ch/en/canton/solothurn/) | DE | 4 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 2500 to 6000 | 2026-11-14 | [Official](https://so.ch/verwaltung/volkswirtschaftsdepartement/amt-fuer-gemeinden/buergerrecht/neubuergerkurse/) |
| BS | [Basel-Stadt](https://www.passklar.ch/en/canton/basel-stadt/) | DE | 2 yrs | Questions in interview | B1/A2 (fide ok) | CHF 900 | 2026-11-10 | [Official](https://bgbasel.ch/de/einbuergerungen/auslaenderinnen-auslaender.html) |
| BL | [Basel-Landschaft](https://www.passklar.ch/en/canton/basel-landschaft/) | DE | 5 yrs | Questions in interview | B1/A2 (fide ok) | CHF 1850 to 4100 | 2026-11-10 | [Official](https://www.lausen.ch/de/verwaltung/dokumente/zentrale-dienste/einbuergerungen/Leitfaden_Staatskunde-BL_Sept2024_Lausen.pdf) |
| SH | [Schaffhausen](https://www.passklar.ch/en/canton/schaffhausen/) | DE | 2 yrs | Questions in interview | B1/A2 (fide ok) | CHF 2100 | 2026-11-10 | [Official](https://www.stadt-schaffhausen.ch/dienste/90122) |
| AR | [Appenzell Ausserrhoden](https://www.passklar.ch/en/canton/appenzell-ausserrhoden/) | DE | 3 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 1100 to 3100 | 2026-11-10 | [Official](https://ar.ch/verwaltung/departement-inneres-und-sicherheit/amt-fuer-inneres/abteilung-buergerrecht-und-zivilstand/einbuergerungen/staatskundetest/) |
| AI | [Appenzell Innerrhoden](https://www.passklar.ch/en/canton/appenzell-innerrhoden/) | DE | 5 yrs | Questions in interview | B1/A2 (fide ok) | CHF 1100 | 2026-11-14 | [Official](https://www.ai.ch/themen/auslaender/einbuergerung) |
| SG | [St. Gallen](https://www.passklar.ch/en/canton/st-gallen/) | DE | 5 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 3000 to 3900 | 2026-11-10 | [Official](https://www.arge.ch/bilang/angebot/einbuergerung-und-staatskunde/staatskundetest) |
| GR | [Graubünden](https://www.passklar.ch/en/canton/graubuenden/) | DE | 5 yrs | Checked by municipality | B1/A2 (fide ok) | CHF 2600 to 3000 | 2026-11-10 | [Official](https://www.gr.ch/DE/institutionen/verwaltung/djsg/afm/dienstleistungen/buergerrecht/Seiten/OrdentlicheEinbuergerungAuslaender.aspx) |
| AG | [Aargau](https://www.passklar.ch/en/canton/aargau/) | DE | 5 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 2350 | 2026-11-10 | [Official](https://www.ag.ch/media/kanton-aargau/dvi/dokumente/arp/buergerrecht-und-personenstand/einbuergerungen/handbuch-ordentliche-einbuergerungen/handbuch-anhang-2-hinweise-testablauf.pdf) |
| TG | [Thurgau](https://www.passklar.ch/en/canton/thurgau/) | DE | 5 yrs | Checked by municipality | B2/B1 (no fide) | CHF 2400 | 2026-11-10 | [Official](https://hz.tg.ch/buergerrecht/ordentliche-einbuergerung.html/9059) |
| TI | [Ticino](https://www.passklar.ch/en/canton/ticino/) | IT | 5 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 1700 to 2200 | 2026-11-10 | [Official](https://www.ifc.ti.ch/fileadmin/DFP/IFC/documenti/corsi/23-24P-SOC-014-corsi-di-formazione-alla-cittadinanza-procedura-certificativa.pdf) |
| VD | [Vaud](https://www.passklar.ch/en/canton/vaud/) | FR | 2 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 725 to 1025 | 2026-11-10 | [Official](https://www.vd.ch/population/population-etrangere/naturalisation/demande-de-naturalisation-ordinaire/test-de-connaissances) |
| VS | [Valais](https://www.passklar.ch/en/canton/valais/) | FR/DE | 5 yrs | Questions in interview | B1/A2 (fide ok) | CHF 1750 | 2026-11-10 | [Official](https://www.vs.ch/fr/web/spm/naturalisation-ordinaire1) |
| NE | [Neuchâtel](https://www.passklar.ch/en/canton/neuchatel/) | FR | 2 yrs | Questions in interview | B1/A2 (fide ok) | CHF 1750 | 2026-11-10 | [Official](https://www.ne.ch/sites/default/files/2026-01/Questionnaire%20avec%20r%C3%A9ponse%20%C3%A9dition%20Janvier%202026.pdf) |
| GE | [Geneva](https://www.passklar.ch/en/canton/geneva/) | FR | 2 yrs | Written knowledge test | B1/A2 (fide ok) | CHF 1350 | 2026-11-10 | [Official](https://www.ge.ch/connaitre-suisse-geneve) |
| JU | [Jura](https://www.passklar.ch/en/canton/jura/) | FR | 2 yrs | Questions in interview | B1/A2 (fide ok) | CHF 600 to 1700 | 2026-11-10 | [Official](https://www.jura.ch/fr/Autorites/Administration/DSJP/SPOP/Naturalisations/Naturalisation-ordinaire/Naturalisation-ordinaire.html) |

---

## Table 2: 4-Canton B2 Spoken Language Trap (NW, SZ, TG, ZG)

The Swiss `fide` language passport only certifies up to **B1**. Applicants in Nidwalden, Schwyz, Thurgau, and Zug who are not exempt under BüV Art. 6 para. 2 must submit a recognised **B2** certificate instead of booking `fide`.

| Code | Canton | Required CEFR | fide Accepted? | Recognised B2 Certificates | Residence | Est. Adult Fee | Source |
|---|---|---|---|---|---:|---|---|
| SZ | [Schwyz](https://www.passklar.ch/en/canton/schwyz/) | B2 spoken / B1 written | No (fide caps at B1) | Goethe, telc, ÖSD, SDS (B2) | 5 yrs | CHF 1000 to 3000 | [Source](https://sz.ch/public/upload/assets/30288/I_Einbuergerung_SZ.pdf?fp=1) |
| NW | [Nidwalden](https://www.passklar.ch/en/canton/nidwalden/) | B2 spoken / B1 written | No (fide caps at B1) | Goethe, telc, ÖSD, SDS (B2) | 5 yrs | CHF 2500 to 3200 | [Source](https://www.nw.ch/_docn/193649/NW-507737-v1-EBO_Merkblatt_Abklarungs-_und_Einburgerungsgesprach_vor_GemeindeApril_2019.PDF) |
| ZG | [Zug](https://www.passklar.ch/en/canton/zug/) | B2 spoken / B1 written | No (fide caps at B1) | Goethe, telc, ÖSD, SDS (B2) | 5 yrs | CHF 2700 | [Source](https://zg.ch/de/migration-integration/einbuergerung/ordentliche-einbuergerung) |
| TG | [Thurgau](https://www.passklar.ch/en/canton/thurgau/) | B2 spoken / B1 written | No (fide caps at B1) | Goethe, telc, ÖSD, SDS (B2) | 5 yrs | CHF 2400 | [Source](https://hz.tg.ch/buergerrecht/ordentliche-einbuergerung.html/9059) |

---

## Table 3: Federal Statutory Rights and Key Court Rulings

| Citation | Authority | Rule / Holding Summary | Official Source |
|---|---|---|---|
| BGE 146 I 49 | Swiss Federal Supreme Court (Bundesgericht / Tribunal federal / Tribunale federale) | Proportionality and ban on trick trivia in interviews | [Official source](https://www.bger.ch/ext/eurospider/live/de/php/aza/http/index.php?highlight_docid=atf%3A%2F%2F146-I-49%3Ade) |
| BGer 1D_3/2026 | Swiss Federal Supreme Court (confirming Verwaltungsgericht Schwyz) | Overall integration outweighs isolated cultural or village-nickname trivia | [Official source](https://www.bger.ch) |
| AG Handbuch Einbuergerungen, Anhang 3 | Kanton Aargau (Departement Volkswirtschaft und Inneres) | Structured interview guidelines and prohibition of stereotype refusals | [Official source](https://www.ag.ch/media/kanton-aargau/dvi/dokumente/arp/buergerrecht-und-personenstand/einbuergerungen/handbuch-ordentliche-einbuergerungen/handbuch-anhang-3-hinweise-einbuergerungsgespraech.pdf) |
| Verwaltungsgericht Aargau WBE.2022.322 | Administrative Court of Canton Aargau | Minority offence threshold (Bagatellschwelle) | [Official source](https://files.entscheidsuche.ch/chunks/AG/OG/006/WBE-2022-322_2022-11-22.pdf) |
| Verwaltungsgericht Aargau WBE.2024.294 | Administrative Court of Canton Aargau | Mild juvenile reprimand (Verweis) does not justify arbitrary refusal | [Official source](https://files.entscheidsuche.ch/chunks/AG/OG/006/WBE-2024-294_2026-01-19.pdf) |
| Verwaltungsgericht Aargau WBE.2024.259 | Administrative Court of Canton Aargau | Promptly rectified minor administrative lapse | [Official source](https://entscheidsuche.ch/docs/AG_Gerichte/AG_OG_006_WBE-2024-259_2026-07-09.pdf) |
| BüG Art. 9 (SR 141.0) | Swiss Federal Assembly (Bundesgesetz über das Schweizer Bürgerrecht) | Formal federal residence prerequisites (Permit C, 10 years, youth double counting) | [Official source](https://www.fedlex.admin.ch/eli/cc/2016/404/de) |
| BüG Art. 11 (SR 141.0) | Swiss Federal Assembly (Bundesgesetz über das Schweizer Bürgerrecht) | Material prerequisites for ordinary naturalisation | [Official source](https://www.fedlex.admin.ch/eli/cc/2016/404/de) |
| BüG Art. 12 (SR 141.0) | Swiss Federal Assembly (Bundesgesetz über das Schweizer Bürgerrecht) | Statutory integration criteria and hardship proportionality (Art. 12 para. 2) | [Official source](https://www.fedlex.admin.ch/eli/cc/2016/404/de) |
| BüG Art. 16 (SR 141.0) | Swiss Federal Assembly (Bundesgesetz über das Schweizer Bürgerrecht) | Mandatory written reasons for any refusal (Begründungspflicht) | [Official source](https://www.fedlex.admin.ch/eli/cc/2016/404/de) |
| BüG Art. 18 (SR 141.0) | Swiss Federal Assembly (Bundesgesetz über das Schweizer Bürgerrecht) | Cantonal and municipal residence requirement (2 to 5 years) | [Official source](https://www.fedlex.admin.ch/eli/cc/2016/404/de) |
| BüG Art. 33 (SR 141.0) | Swiss Federal Assembly (Bundesgesetz über das Schweizer Bürgerrecht) | Countable residence permit categories (B/C full, F half, L/N zero) | [Official source](https://www.fedlex.admin.ch/eli/cc/2016/404/de) |
| BüG Art. 35 (SR 141.0) | Swiss Federal Assembly (Bundesgesetz über das Schweizer Bürgerrecht) | Cost-covering fee principle (Kostendeckungsprinzip) | [Official source](https://www.fedlex.admin.ch/eli/cc/2016/404/de) |
| BüV Art. 2 (SR 141.01) | Swiss Federal Council (Bürgerrechtsverordnung) | Familiarity with Swiss living conditions (civic knowledge and social contacts) | [Official source](https://www.fedlex.admin.ch/eli/cc/2016/543/de) |
| BüV Art. 6 (SR 141.01) | Swiss Federal Council (Bürgerrechtsverordnung) | Federal language floor (B1 spoken, A2 written), dialect non-requirement, and exemptions | [Official source](https://www.fedlex.admin.ch/eli/cc/2016/543/de) |
| BüV Art. 7 (SR 141.01) | Swiss Federal Council (Bürgerrechtsverordnung) | 3-year social assistance lookback (Sozialhilfe) | [Official source](https://www.fedlex.admin.ch/eli/cc/2016/543/de) |

---

## Table 4: 28 February 2027 Popular Initiative ("Demokratie-Initiative", Art. 38 BV) and Official BFS STATPOP 2021-2025 Totals

*Politically neutral factual summary compiled from official Swiss federal sources ([admin.ch](https://www.admin.ch/gov/en/start/documentation/votes.html), [Federal Chancellery dossier](https://www.bk.admin.ch/ch/d/pore/vi/vis541.html), [BBl 2025 3372](https://www.fedlex.admin.ch/eli/fga/2025/3372/de), [BBl 2026 2714](https://www.fedlex.admin.ch/eli/fga/2026/2714/de)). Emphanic (Passklar) takes no Ja or Nein stance on the 28 February 2027 federal vote.*

### 4a. Neutral Status-Quo vs Initiative Matrix (2027-02-28)

| Dimension | Current Law (Status Quo: BüG / BüV) | Popular Initiative ("Demokratie-Initiative", Art. 38 BV) |
|---|---|---|
| Governance levels | 3 levels: Confederation (SEM), 26 cantons, and municipalities (Gemeinden) | Uniform federal competence for ordinary naturalisation (amending Art. 38 Federal Constitution) |
| Federal residence and permit | 10 years in Switzerland (3 of last 5; ages 8 to 18 count double, minimum 6 real years) plus Permit C | 5 years lawful residence in Switzerland (no mandatory Permit C requirement) |
| Cantonal and municipal residence | 2 to 5 years in canton (and often municipality) depending on cantonal law (Art. 18 BüG) | No separate cantonal or municipal residence hurdle in ordinary naturalisation |
| Language and integration | Federal floor B1 spoken / A2 written (Art. 6 BüV); 4 cantons (NW, SZ, TG, ZG) require B2 spoken / B1 written | Basic knowledge of a national language plus no long-term prison sentence and no threat to internal or external security |
| Fees / Federal authorities' recommendation | CHF 100 federal fee plus cantonal and municipal cost-covering fees (roughly CHF 600 to CHF 6,000 for one adult) | Federal Council and Parliament recommended rejection without counter-proposal (BBl 2025 3372, BBl 2026 2714) |

### 4b. Official BFS STATPOP Naturalisations by Canton (2021-2025)

Source: [BFS STAT-TAB `px-x-0103030100_102`](https://www.pxweb.bfs.admin.ch/pxweb/de/px-x-0103030100_102/px-x-0103030100_102/px-x-0103030100_102.px/). Switzerland recorded **40'672** naturalisations in 2025, compared with **36'994** in 2021 (**+9.9%** over 5 years).

| Code | Canton | 2021 | 2022 | 2023 | 2024 | 2025 | 5-Yr Change |
|---|---|---:|---:|---:|---:|---:|---:|
| ZH | Zurich | 9'786 | 10'614 | 8'834 | 9'673 | 10'817 | +10.5% |
| BE | Bern | 2'185 | 3'614 | 2'825 | 3'198 | 3'491 | +59.8% |
| LU | Lucerne | 1'165 | 1'402 | 1'203 | 1'461 | 1'311 | +12.5% |
| UR | Uri | 47 | 58 | 47 | 52 | 63 | +34.0% |
| SZ | Schwyz | 457 | 518 | 485 | 536 | 416 | -9.0% |
| OW | Obwalden | 48 | 52 | 70 | 53 | 37 | -22.9% |
| NW | Nidwalden | 66 | 72 | 70 | 92 | 99 | +50.0% |
| GL | Glarus | 123 | 67 | 133 | 76 | 123 | 0.0% |
| ZG | Zug | 514 | 838 | 812 | 738 | 755 | +46.9% |
| FR | Fribourg | 1'224 | 676 | 1'203 | 715 | 992 | -19.0% |
| SO | Solothurn | 620 | 993 | 823 | 877 | 751 | +21.1% |
| BS | Basel-Stadt | 1'279 | 1'543 | 1'364 | 1'289 | 1'465 | +14.5% |
| BL | Basel-Landschaft | 1'035 | 1'117 | 906 | 1'049 | 1'212 | +17.1% |
| SH | Schaffhausen | 291 | 445 | 334 | 377 | 419 | +44.0% |
| AR | Appenzell Ausserrhoden | 92 | 127 | 87 | 75 | 134 | +45.7% |
| AI | Appenzell Innerrhoden | 19 | 2 | 3 | 7 | 11 | -42.1% |
| SG | St. Gallen | 2'236 | 2'012 | 1'459 | 1'774 | 2'110 | -5.6% |
| GR | Graubünden | 385 | 440 | 415 | 442 | 730 | +89.6% |
| AG | Aargau | 2'346 | 2'875 | 2'733 | 2'642 | 3'335 | +42.2% |
| TG | Thurgau | 949 | 765 | 1'258 | 844 | 992 | +4.5% |
| TI | Ticino | 1'379 | 1'831 | 837 | 1'583 | 1'132 | -17.9% |
| VD | Vaud | 6'624 | 6'563 | 8'947 | 5'364 | 5'327 | -19.6% |
| VS | Valais | 958 | 966 | 1'019 | 932 | 1'162 | +21.3% |
| NE | Neuchâtel | 622 | 584 | 590 | 547 | 802 | +28.9% |
| GE | Geneva | 2'391 | 3'155 | 4'583 | 5'308 | 2'830 | +18.4% |
| JU | Jura | 153 | 157 | 161 | 208 | 156 | +2.0% |
| **CH** | **Switzerland Total** | **36'994** | **41'486** | **41'201** | **39'912** | **40'672** | **+9.9%** |

---

## Table 5: Swiss CEFR Language Requirements Matrix (C-Permit vs Ordinary Naturalisation)

Official Swiss CEFR spoken and written thresholds across settlement permits (Permit C) and ordinary naturalisation. Note the ***fide* B1 ceiling**: the Swiss *fide* language passport certifies up to **B1** only. In the 4 higher-bar cantons (**NW, SZ, TG, ZG**), *fide* is not sufficient for ordinary naturalisation; applicants who are not exempt under Art. 6 para. 2 BüV need a recognised **B2** certificate (such as Goethe, telc, ÖSD, SDS, DELF/DALF, CELI, or CILS).

| Pathway | Residence Baseline | Spoken CEFR | Written CEFR | Legal Basis | *fide* Accepted? | Notes and Recognised Certificates |
|---|---|---|---|---|---|---|
| Early 5-yr C-Permit (vorzeitige Niederlassungsbewilligung) | 5 yrs (Permit B + integration) | **B1** | **A1** | [Art. 34 para. 4 AIG](https://www.fedlex.admin.ch/eli/cc/2007/758/de), [Art. 62 para. 1 VZAE](https://www.fedlex.admin.ch/eli/cc/2007/759/de) | Yes | *fide* covers B1 spoken and A1 written in the local national language. |
| Regular 10-yr C-Permit (ordentliche Niederlassungsbewilligung) | 10 yrs (5 yrs under treaties) | **A2** | **A1** | [Art. 34 para. 2 AIG](https://www.fedlex.admin.ch/eli/cc/2007/758/de), [Art. 60 VZAE](https://www.fedlex.admin.ch/eli/cc/2007/759/de) | Yes | *fide* covers A2 spoken and A1 written; settlement-treaty exemptions may apply. |
| Ordinary Naturalisation (federal minimum, 22 cantons) | 10 yrs CH + Permit C + 2 to 5 yrs canton | **B1** | **A2** | [Art. 6 BüV](https://www.fedlex.admin.ch/eli/cc/2016/543/de) | Yes | *fide* covers B1 spoken and A2 written; Art. 6 para. 2 BüV exemptions apply. |
| Ordinary Naturalisation (4 higher-bar cantons: NW, SZ, TG, ZG) | 10 yrs CH + Permit C + 5 yrs canton | **B2** | **B1** | [Art. 6 BüV](https://www.fedlex.admin.ch/eli/cc/2016/543/de) + cantonal law | **No (*fide* B1 ceiling)** | *fide* certifies up to B1 only; requires a recognised B2 certificate (Goethe, telc, ÖSD, SDS, DELF/DALF, CELI, CILS) unless exempt. |

---

## How to Cite

Please credit **Emphanic (Passklar)** with a link to [https://www.passklar.ch/data/](https://www.passklar.ch/data/) under CC BY 4.0:

```bibtex
@dataset{emphanic_2027_swiss_naturalisation_open_data,
  author       = {Suter, Tom},
  title        = {Swiss Naturalisation Open Data (2027): Cantons, Top 50 Municipalities, Fees, Language Bars and Statutory Rights},
  year         = {2027},
  publisher    = {Emphanic / Zenodo},
  version      = {2027.1.2},
  doi          = {10.5281/zenodo.24951348},
  url          = {https://doi.org/10.5281/zenodo.24951348},
  license      = {CC-BY-4.0}
}
```

---

## Live Endpoints on passklar.ch

- Open Data Hub: https://www.passklar.ch/data/
- Canton Reference JSON: https://www.passklar.ch/data/swiss-naturalisation-cantons-2027.json
- 2027 Atlas JSON: https://www.passklar.ch/data/swiss-naturalisation-atlas-2027.json
- Interactive 2027 Atlas: https://www.passklar.ch/atlas-2027/
- Zero-Cookie Embeds: https://www.passklar.ch/embed/atlas/, https://www.passklar.ch/embed/cost/, https://www.passklar.ch/embed/eligibility/, https://www.passklar.ch/embed/quiz/
- Multilingual AI Indexes: https://www.passklar.ch/llms.txt, https://www.passklar.ch/llms-full.txt, https://www.passklar.ch/llms-de.txt, https://www.passklar.ch/llms-fr.txt, https://www.passklar.ch/llms-it.txt
- Passklar App (iOS & Android, free start, CHF 9.90 one-time Passklar Komplett, no subscription): https://www.passklar.ch/
