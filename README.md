# World Semiconductor Fab Map — dataset

Data behind the **Xsciens World Semiconductor Fab Map**, an interactive map of chip fabs and back-end sites with process nodes, status, construction timelines, investment and subsidies.

- Interactive map (English): https://www.xsciens.com/en/semi-fab-map-en/
- Interactive map (Japanese): https://www.xsciens.com/semi-fab-map/

## Files (latest: December 19, 2026)

| File | Rows | Contents |
|---|---|---|
| `xsciens-semiconductor-fab-map-en-2026-12-19.csv` | 263 | Fabs and back-end sites of 22 companies (20 chipmakers plus ASE and Amkor), English |
| `xsciens-semiconductor-fab-map-ja-2026-12-19.csv` | 263 | Same data, Japanese |
| `xsciens-chip-equipment-materials-en-2026-12-13.csv` | 60 | Sites of 24 chip equipment and materials makers (12 Japanese), English |
| `xsciens-chip-equipment-materials-ja-2026-12-13.csv` | 60 | Same data, Japanese |

Older snapshots (`*-2026-12-12.csv`, 254 sites) are kept for reference.

All files are UTF-8 with a BOM, so they open directly in Excel.

## Makers covered

TSMC, Samsung, Intel, SK hynix, Micron, Kioxia, SMIC, Hua Hong, YMTC, CXMT, GlobalFoundries, UMC, PSMC, Texas Instruments, STMicroelectronics, Infineon, NXP, Renesas, Sony, Rapidus, plus the outsourced assembly and test companies ASE (including SPIL) and Amkor.

### Columns (fab map)

maker, site, city, country, country_code, type, process_node_nm, wafer_mm, status, start_year, verification, advanced_packaging_hbm, investment, subsidies_support, capacity, notes, timeline, sources, source_urls

- `verification`: whether the site is listed on the maker's official site ("Confirmed") or not yet confirmed
- `status`: Operating, Under construction or Planned
- `process_node_nm`: blank when not disclosed
- `advanced_packaging_hbm`: marks sites for 2.5D/3D packaging (such as CoWoS) and HBM stacking and test
- Investment, subsidies, timeline and sources are filled for major projects with public figures; `source_urls` lists one link per source. For US sites, CHIPS Act awards follow GAO-26-107882.

### Columns (equipment and materials)

company, hq_country, type (Equipment / Materials), site, city, country, country_code, status, start_year, investment, notes, timeline, sources, source_urls

## Changes

- **2026-12-19**: Added Kioxia's planned third Kitakami fab (K3, operation targeted in fiscal 2029), for 263 sites. Added the equipment and materials dataset (24 makers, 60 sites).
- **2026-12-12**: Added advanced packaging and HBM sites, ASE (including SPIL) and Amkor (262 sites).
- **2026-12-12**: First release (254 sites).

## License

CC BY 4.0. You may reuse the data, including commercially, if you credit **Xsciens** and link to https://www.xsciens.com/en/semi-fab-map-en/.

### How to cite

Xsciens (2026). World Semiconductor Fab Map: sites, process nodes and construction timelines. Updated December 19, 2026. https://www.xsciens.com/en/semi-fab-map-en/

## Corrections

Locations, nodes and dates include secondary sources and approximations, and dates include announced plans. Spotted a missing fab or an outdated status? Please open an issue with a source link.
