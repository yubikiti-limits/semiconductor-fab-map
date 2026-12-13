# World Semiconductor Fab Map — dataset

An open dataset of **254 semiconductor fabs from 20 makers** worldwide, with process node, wafer size, status (operating / under construction / planned), start year, and — where public — investment, subsidies, capacity, construction timeline and source links.

- **Interactive map (English):** https://www.xsciens.com/en/semi-fab-map-en/
- **Interactive map (Japanese / 日本語):** https://www.xsciens.com/semi-fab-map/
- **Publisher:** [Xsciens](https://www.xsciens.com/)
- **Data as of:** 2026-12-12 (reviewed monthly; changes are logged at the bottom of the map page)

## Files

| File | Language | Rows |
|---|---|---|
| `xsciens-semiconductor-fab-map-en-2026-12-12.csv` | English | 254 |
| `xsciens-semiconductor-fab-map-ja-2026-12-12.csv` | Japanese | 254 |

UTF-8 with BOM (opens correctly in Excel).

## Columns (English file)

`maker`, `site`, `city`, `country`, `country_code`, `type`, `process_node_nm`, `wafer_mm`, `status`, `start_year`, `verification`, `investment`, `subsidies_support`, `capacity`, `notes`, `timeline`, `sources`, `source_urls`

- `verification`: whether the site is listed on the maker's official site ("Confirmed") or not yet confirmed.
- Investment, subsidy and timeline fields are filled only for projects with public figures (61 projects). For US sites, CHIPS Act awards follow GAO-26-107882.

## Makers covered

TSMC, Samsung, Intel, SK hynix, Micron, Kioxia, SMIC, Hua Hong, YMTC, CXMT, GlobalFoundries, UMC, PSMC, Texas Instruments, STMicroelectronics, Infineon, NXP, Renesas, Sony, Rapidus.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt the data, including commercially, as long as you credit **"Xsciens — World Semiconductor Fab Map"** with a link to https://www.xsciens.com/en/semi-fab-map-en/.

## How to cite

> Xsciens. *World Semiconductor Fab Map* (dataset, 2026-12-12). https://www.xsciens.com/en/semi-fab-map-en/

## Corrections

Spotted a missing fab or an outdated status? Please open an issue with a source link.
