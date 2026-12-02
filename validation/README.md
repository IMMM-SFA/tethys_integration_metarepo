# Tethys validation pipeline

Numbered pipeline that validates historical Tethys water-demand outputs against the 2025 USGS HUC12 monthly water-use reanalysis over 2010-2019, runs the multi-sector downscaling sensitivity analyses, and generates the publication figures and Table 4 metrics for the Tethys data paper (`../paper/main_v6.tex`).

For detailed methodology, full perturbation results, and reproduction notes for the sensitivity experiments (stages 7 and 8), see [SENSITIVITY.md](SENSITIVITY.md).

## Script inventory

Run numbered stages in order for a full rebuild from raw Tethys and USGS outputs (`1a -> 2a -> 3 -> 4a/4b -> 5a/5b -> 6 -> 7/8`). Stages `1b` and `1c` are siblings of `1a`, not sequential successors.

| Stage | File | Lang | Purpose |
|---|---|---|---|
| 1a | [1a-postprocess-tethys.py](1a-postprocess-tethys.py) | Python | Area-weight the Tethys 1/8° grid to HUC2/4/6/8 polygons with `xagg`, cache `pixel_area_proportion_*_huc{N}.csv`, and write per-scenario HUC CSVs and `tethys_dominant_sector_grid_*.csv`. Reads `_with_losses` files for Irrigation. |
| 1b | [1b-process-previous-tethys.R](1b-process-previous-tethys.R) | R | Sibling of `1a`; reprocesses prior-version Tethys (Khan et al., 2023) outputs at HUC6 for v2-vs-v1 comparison. |
| 1c | [1c-spatial-weight-huc-tethys-grid-gwfrac.py](1c-spatial-weight-huc-tethys-grid-gwfrac.py) | Python | Sibling of `1a`; area-weights `gridded_runoff_shares.nc` to HUC2/4/6/8 while preserving GW/SW fractions. |
| 2a | [2a-process-usgs-data.R](2a-process-usgs-data.R) | R | Reshapes the 2025 USGS HUC12 monthly reanalysis CSVs (public supply, irrigation, thermoelectric; withdrawals and consumption) into normalized HUC12 CSVs under `data/`. |
| 3 | [3-combine-usgs-tethys.R](3-combine-usgs-tethys.R) | R | Aggregates USGS HUC12 monthly data to HUC2/4/6/8, converts MGD to km³/month, and joins with Tethys HUC CSVs into `data/huc{02,04,06,08}-{Sector}-{type}-usgs-tethys.csv`. |
| 4a | [4a-compare-tethys-usgs.R](4a-compare-tethys-usgs.R) | R | Exploratory HUC6 comparison plots written to `figures/`. |
| 4b | [4b-compare-tethys-usgs-huc12.R](4b-compare-tethys-usgs-huc12.R) | R | Exploratory HUC12 comparison plots written to `figures/`. |
| 5a | [5a-demand-sector-by-grid-cell.py](5a-demand-sector-by-grid-cell.py) | Python | Computes historical cell-wise dominant-sector grids (`data/tethys_{withdrawals,consumption}_dominant_sector_by_grid_cell.csv`). |
| 5b | [5b-paper-figures.R](5b-paper-figures.R) | R | Active publication figure generator: produces paper Figure 1, Figures 3-7 (HUC6 validation harmonized to 2010-2019), and Figure 8 (1975-2100 scenario projections). |
| 6 | [6-compute-table2-metrics.py](6-compute-table2-metrics.py) | Python | Computes 2010-2019 HUC6 withdrawal validation metrics (`validation-metrics.csv`) for paper Table 4 (Domestic with both 1.12x scaled and unscaled USGS Public Supply, Electricity, Irrigation). |
| 7 | [7-eq5-hdd-cdd-thresholds.py](7-eq5-hdd-cdd-thresholds.py) | Python | Standalone Electricity Eq. 5 HDD/CDD regime threshold sensitivity test (±50% around 650/450 under unweighted illustrative load shares). See [SENSITIVITY.md](SENSITIVITY.md). |
| 8 | [8-multisector-sensitivity.py](8-multisector-sensitivity.py) | Python | Multi-sector spatial-proxy (Eq. 3), groundwater source-share (Eq. 8), and temporal-weight (Eqs. 4-7) sensitivity analysis producing paper Figure 9 and summary CSVs. See [SENSITIVITY.md](SENSITIVITY.md). |

Notes on legacy and relocated scripts:

- `5a-paper-figures-save.R` is a pre-`paths.yml` snapshot of `5b-paper-figures.R` with hard-coded paths, kept only for reference.
- `old/5c-scenarios-timeseries.R` and `old/5d-dominant-sector-map.py` are archived earlier versions of Figure 8 and Figure 1; both figures are now produced by `5b-paper-figures.R`.
- The USGS groundwater/surface-water split script (`2b-process-usgs-gwsw-split.R`) lives next to its consumer at [../scripts/2_postprocess/adjust_runoff_shares/](../scripts/2_postprocess/adjust_runoff_shares/) and is not part of this pipeline.

## Manuscript deliverables map

All manuscript figures and validation tables are built from this directory (except Figure 2, which is compiled from `../paper/flow-chart.tex`):

| Paper item | Script | Output files |
|---|---|---|
| Figure 1 (dominant sector map) | `5b-paper-figures.R` | `usage1-dominant-sector-tethys-grid.png` |
| Figures 3-7 (HUC6 validation, 2010-2019) | `5b-paper-figures.R` | `val1-huc06-usgs-tethys-annual-total.png`, `val2-huc06-usgs-tethys-annual-total-pdiff.png`, `val3-huc06-pdiff-usgs-tethys.png`, `val4-huc06-scatter-usgs-tethys.png`, `val5-huc06-usgs-tethys-monthly-total.png` |
| Figure 8 (CONUS scenario projections, 1975-2100) | `5b-paper-figures.R` | `usage2-projections-annual-conus-timeseries.png` |
| Figure 9 (multi-sector downscaling sensitivity) | `8-multisector-sensitivity.py` | `val6-multisector-sensitivity.png`, `sensitivity-spatial-huc6.csv`, `sensitivity-temporal-monthly.csv` |
| Table 4 (HUC6 withdrawal metrics, 2010-2019) | `6-compute-table2-metrics.py` | `validation-metrics.csv` |
| Supplemental Eq. 5 regime partition check | `7-eq5-hdd-cdd-thresholds.py` | `eq5-hdd-cdd-sensitivity.png`, `eq5-hdd-cdd-sensitivity-summary.csv`, `eq5-hdd-cdd-sensitivity-monthly-profile.csv` |

The filename `6-compute-table2-metrics.py` retains the earlier `table2` label from a prior manuscript revision; its output populates Table 4 of `main_v6.tex`.

## Configuration

Every active stage resolves its input and output paths from [paths.yml](paths.yml) using `yaml.safe_load` (Python) or `yaml::read_yaml` (R). Retarget machine-specific paths there rather than editing individual scripts. Relative values resolve from `validation/` (the working directory used by pixi tasks).

Keys in `paths.yml`:

- `tethys_output_canonical`, `tethys_output_raw`: Tethys output roots (`5b`, `6`, `8` read canonical; `1a`, `1c`, `5a` read raw). Both currently point to the same USGS-adjusted tree (`output_adjusted_usgs_method2`), which produced every published figure and Table 4 metric. Do not split them without regenerating downstream outputs.
- `tethys_validation_csv_pattern`: per-HUC Tethys CSV template used by `4b`, formatted with `{sector}`, `{demand_type}`, `{huc_level}`.
- `usgs_public_supply_cu`, `usgs_public_supply_wd`, `usgs_irrigation_cu`, `usgs_irrigation_wd`, `usgs_thermoelectric`: 2025 USGS HUC12 monthly water-use reanalysis CSVs consumed by `2a`.
- `huc{2,4,6,8,12}_shapefile`, `state_shapefile`: USGS Watershed Boundary Dataset polygons and CONUS state borders (`huc6_shapefile` defaults to `../data/shapefiles/HUC6/HUC6.shp`; the other shapefiles resolve from an external volume by default).
- `data_dir`, `figures_dir`, `paper_figures_dir`: local CSV cache (`data/`), local figure output (`figures/`), and paper submodule figure directory (`../paper/figures/`).
- `main_data_dir`: repo input-data root (`../data`), used by `7` and `8` for historical TGW HDD/CDD/Tavg NetCDFs, region masks, SSP population rasters, Demeter cropland, GLW 3 livestock rasters, GPPD/IM3 power plants, and `DomesticR.nc`.
- `reference_data_dir`: shared reference data (`../scripts/3_config/reference_data`), used by `8` for `counties.tif`, `county_names.csv`, and USGS 2015 county water use (`usco2015v2.0.csv`).
- `raw_runoff_shares_hist`: unadjusted GCAM-USA historical runoff-share NetCDF (`../scripts/2_postprocess/adjust_runoff_shares/gridded_runoff_shares_hist.nc`), used by `8` for the Eq. 8 groundwater source-share sensitivity test.

Stages `1a`, `1c`, `5a`, `5b` (Figure 8), and `8` require `tethys_output_canonical` / `tethys_output_raw` mounted. Stages `2a` and `4b` require the USGS 2025 CSVs and HUC12 shapefile. Stages `4a`, `5b` (Figures 1 and 3-7), and `6` read primarily from `validation/data/` plus the HUC6 and state shapefiles.

## Environment

[pixi.toml](pixi.toml) pins one mixed Python/R environment (`osx-arm64`) covering every stage: R 4.4+ (`tidyverse`, `sf`, `ncdf4`, `scico`, `ggthemes`, `yaml`) and Python (`xarray`, `geopandas`, `xagg`, `rioxarray`, `matplotlib`, `netcdf4`, `numpy`, `pandas`, `dask`, `pyyaml`, with `rasterio` and `scipy` installed as transitive dependencies).

```bash
cd validation
pixi install
```

## Running

Pixi tasks defined in `pixi.toml`:

```bash
cd validation
pixi run postprocess-tethys                      # 1a
pixi run process-usgs                            # 2a
pixi run combine-usgs-tethys                     # 3
pixi run compare-huc                             # 4a
pixi run compare-huc12                           # 4b
pixi run demand-sector-by-grid-cell              # 5a
pixi run paper-figures                           # 5b (writes figures/ and ../paper/figures/)
pixi run python 6-compute-table2-metrics.py      # 6 (Table 4 CSV)
pixi run python 7-eq5-hdd-cdd-thresholds.py      # 7 (standalone Eq. 5 sensitivity)
pixi run sensitivity                             # 8 (Figure 9 + sensitivity CSVs)
```

## Outputs

- Local figures and CSVs land in `figures/` (gitignored, except `figures/val6-multisector-sensitivity.png` tracked for [SENSITIVITY.md](SENSITIVITY.md)).
- Paper figures and metrics CSVs are mirrored to `../paper/figures/` (inside the `paper/` git submodule).
- In `5b-paper-figures.R`, paper writes are controlled by `write_to_paper <- TRUE` near the top of the script (line 32); set it to `FALSE` for a local-only test run.
- Stages `6` and `8` always write both figures and CSVs to `figures/` and `../paper/figures/`. Stage `7` writes its PNG to both directories and its two CSVs to `../paper/figures/`.

## Sensitivity analysis

Two scripts evaluate sensitivity to Tethys downscaling assumptions:

- `8-multisector-sensitivity.py` (`pixi run sensitivity`) is the primary manuscript analysis (Figure 9). It tests 13 spatial-proxy and groundwater source-share perturbations across all six sectors in 2015 at the HUC6 scale, plus monthly temporal-weight perturbations across Irrigation (Eq. 4), Electricity (Eqs. 5-6), Domestic (Eq. 7), and the uniform 1/12 sectors over 2010-2019 against USGS monthly profiles.
- `7-eq5-hdd-cdd-thresholds.py` is an earlier standalone diagnostic isolating the Eq. 5 Electricity HDD/CDD case partition (`(650, 450)` ±50%) under unweighted CONUS averages and illustrative load shares `(0.20, 0.40, 0.40)`.

See [SENSITIVITY.md](SENSITIVITY.md) for the full design, equations, quantitative tables, caveats, and reproduction guide.

## Conventions

- **Validation window:** Paper validation figures (`5b`), Table 4 metrics (`6`), and temporal sensitivity profiles (`7`, `8`) are harmonized strictly to 2010-2019 (the 10-year overlap between the 1980-2019 historical Tethys run and all three USGS HUC12 reanalysis sectors).
- **Domestic scaling:** `4a-compare-tethys-usgs.R`, `5b-paper-figures.R`, and `6-compute-table2-metrics.py` scale USGS Public Supply by `1.12` to approximate self-supplied domestic withdrawals included in Tethys `Domestic` (`6` also reports unscaled metrics alongside the scaled row). Keep all three scripts in sync if that factor changes.
- **Irrigation conveyance losses:** `1a-postprocess-tethys.py` and `5a-demand-sector-by-grid-cell.py` read `Irrigation_*_with_losses.nc`; `5b-paper-figures.R` (Figure 8 scenario projections) and `8-multisector-sensitivity.py` read `Irrigation_withdrawals.nc` (without conveyance losses; conveyance losses add +20.5% in 2015, 140.0 vs. 116.2 km³/yr).
- **HUC scales:** 2, 4, 6, 8, and 12. Primary paper validation uses HUC6 (329 active CONUS basins for Domestic, 227 for Electricity withdrawals, 316 for Irrigation).
- **Units:** Tethys/GCAM in km³/yr (annual) or km³/month (monthly); USGS in MGD. Conversions used across scripts: `km3_per_year_TO_mgd = 264172.05124 / 365` and `km3_in_one_million_gallons = 3.785412e-06`.
- **Sectors:** `Domestic`, `Electricity`, `Irrigation`, `Livestock`, `Manufacturing`, `Mining`.
- **Scenarios:** `historical` (1980-2019 in published records; GCAM-USA anchor from 1975) and eight futures `rcp{45,85}{cooler,hotter}_ssp{3,5}` (2020-2100). Figure 8 joins historical and future traces at 2020 for visual continuity.
- **Dominant-sector palette:** Okabe-Ito (Wong, 2011), defined in `5b-paper-figures.R`.

## R formatting

Local formatter settings live in [air.toml](air.toml) (line width 120, 2-space indent). Format R scripts from this directory with `air format .`.
