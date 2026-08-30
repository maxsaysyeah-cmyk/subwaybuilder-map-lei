# Leipzig-Halle Metropolitan Area — Subway Builder Custom Map

**City code:** `LEI` · **Version:** 0.17.0 · **Format:** Railyard ZIP Import

> The Leipzig-Halle metropolitan area in central Germany — one of the largest polycentric urban regions in the country, spanning two federal states (Saxony and Saxony-Anhalt).

---

## Overview

This map covers the full **Leipzig-Halle metropolitan region**, including the cities and towns of:

- **Leipzig** (incl. districts Grünau, Connewitz, Gohlis, Reudnitz, Schönefeld, …)
- **Halle (Saale)**
- Merseburg, Schkeuditz
- **Leipzig/Halle Airport (LEJ)**
- Eilenburg, Wurzen, Grimma (east)
- Borna, Böhlen (south)

**Bounding box:** `11.80, 51.20 → 12.95, 51.75`

---

## Map Statistics

| Category | Value |
|---|---|
| Residents | 1,431,840 |
| Jobs | 479,137 |
| Commuter relations (pops) | 69,325 |
| Demand points | 5,743 |
| Special demand points | 15 |

### Special Demand Points

Key destinations modelled as distinct high-traffic demand points:

**Leipzig**
- Universität Leipzig
- HTWK Leipzig (University of Applied Sciences)
- Messe Leipzig (Trade Fair)
- Leipzig Hauptbahnhof (Central Station)
- Zoo Leipzig
- Red Bull Arena

**Halle (Saale)**
- Martin-Luther-Universität Halle-Wittenberg
- Universitätsklinikum Halle (University Hospital)
- Halle Hauptbahnhof

**Region**
- Leipzig/Halle Airport (LEJ) — modelled with airport-appropriate demand timing
- Major industrial and commercial clusters (BMW plant, DHL hub area, chemical industry Leuna/Bitterfeld corridor)

---

## Data Sources

| Data | Source |
|---|---|
| Streets, POIs, building footprints | OpenStreetMap via Geofabrik (Saxony + Saxony-Anhalt) |
| Building footprints (supplemental) | Overture Maps |
| Building heights | OSM `building:levels` / `height` tags (where available) |
| Population (residents) | [Zensus 2022](https://www.destatis.de/static/DE/zensus/gitterdaten/Zensus2022_Bevoelkerungszahl.zip) — 100 m grid, aggregated to 500 m cells |
| Employment (jobs) | Bundesagentur für Arbeit, municipal level (table 13111-01-03) |
| Commuter driving times | [OSRM](https://project-osrm.org/) routing on local OSM extract |
| Map tiles | Generated with [Depot](https://github.com/subway-builder-modded/depot) + [Planetiler](https://github.com/onthegomap/planetiler) |

---

## Installation

### Requirements

- [Subway Builder](https://www.subwaybuilder.com/) with **Railyard** (modding tool)

### Steps

1. Download `LEI.zip` from the [Releases](../../releases) page.
2. Open **Railyard**.
3. Navigate to **Library → Import Assets**.
4. Select the downloaded `LEI.zip`.
5. Launch **Subway Builder** and select **Leipzig-Halle** from the city list.

### ⚠️ Important: Re-importing / Updating

Railyard aggressively caches city data. If you are **updating** from an older version of this map (or if the import appears to load old data), you **must** do the following before importing:

1. **Delete the cached city folder:**
   ```
   C:\Users\<YourUsername>\AppData\Roaming\metro-maker4\cities\data\LEI\
   ```
2. **Fully close** both Railyard and Subway Builder (do not just minimize).
3. **Restart** Railyard.
4. Then import the new ZIP as described above.

Skipping these steps will silently load the old version even if the import appears to succeed.

---

## Known Limitations

**Building heights:** Only ~12–14% of buildings in the region have height data in OSM (`building:levels` or `height` tags). The rest use a realistic default (9 m / ~3 floors). A small number of buildings may have implausible heights due to errors in the source data.

**Leisure demand timing:** Venues like Zoo Leipzig and Red Bull Arena are currently modelled with commuter-style demand timing rather than leisure/event timing. This may affect how Subway Builder distributes passenger loads throughout the day.

**Walking share in dense city center:** Some central demand points show a high walking share, which may underestimate transit ridership in the inner city.

---

## Built With

- [Depot](https://github.com/subway-builder-modded/depot) — map build pipeline
- [Planetiler](https://github.com/onthegomap/planetiler) — PMTiles generation
- [OSRM](https://project-osrm.org/) — routing engine for commuter driving times
- [osmium-tool](https://osmcode.org/osmium-tool/) — OSM data preprocessing

---

## Contributing / Feedback

Found an issue or want to suggest an improvement? Open an issue or reach out on the [Subway Builder Modded Discord](https://discord.com/channels/1420846272545296470/1472331743154671709).

---

## License

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL).  
Population data © Statistisches Bundesamt (Destatis), Zensus 2022.  
Employment data © Bundesagentur für Arbeit.  
Scripts and configuration in this repository are released under the [MIT License](LICENSE).
