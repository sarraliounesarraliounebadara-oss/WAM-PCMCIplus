# West African monsoon · Daily indices and figure scripts

This repository accompanies *Synoptic-scale links of the West African monsoon revealed by causal discovery: a common core, sector-specific couplings* by Ibourahima Kebe, Ismaila Diallo, Alioune Badara Sarr and Raguilignaba Sam.

The study examines daily variability during June–September (JJAS) 1985–2014 over the Guinean coast (4–10°N), the Sahel (10–18°N) and the Saharan transition (18–25°N), between 18°W and 15°E.

**Scope.** The code prepares regional indices from preprocessed NetCDF files and draws Figures 1–10. Figure 4 runs without data. The other figures require external inputs. The scripts that fit the PCMCI+ networks, resample summers, build the gridded caches and run the sensitivity analyses are outside this release. The repository contains no climate data or fitted networks.

## Run Figure 4

Run these commands from the repository root with Bash and Python 3.12.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install numpy matplotlib
python3 scripts_figures_manuscrit/fig04_hypothesis_matrix.py --out resultats
```

[The script](scripts_figures_manuscrit/fig04_hypothesis_matrix.py) saves the matrix as `resultats/figures/Fig04_hypothesis_matrix.png` and a PDF with the same base name. It encodes the signs and lags proposed before estimating the networks.

## Prepare the daily indices

Install the remaining dependencies in the same environment. The versions in [requirements.txt](requirements.txt) were tested with synthetic inputs. They describe the execution test, which did not evaluate the scientific results.

```bash
python3 -m pip install -r requirements.txt
```

[01_prepare_indices.py](scripts_figures_manuscrit/01_prepare_indices.py) reads six files from the directory passed to `--data`. The table lists the local filenames and variable names that the script expects. Some filenames cover a longer period than the analysis.

| File in `data/` | Variables |
| --- | --- |
| `CHIRPS.1985-2024.JJAS.0p25.nc` | `precip` |
| `TAMSAT.1985-2024.JJAS.0p25.nc` | `rfe` |
| `OLR_WestAfrica_MJJASO_1985-2024_converti.nc` | Hourly ERA5 `olr` |
| `ERA5_Atmos_pressure_daily_JJAS_1985-2024.nc` | `u`, `v`, `q` at 600, 700 and 850 hPa |
| `ERA5_msl_single_daily_JJAS_1985-2024.nc` | `msl` in Pa |
| `ERA5_SST_daily_mean_1985-2014.nc` | `sst` |

For the main network, also supply daily zonal and meridional integrated vapor transport (IVT) from the surface to 300 hPa. The script computes convergence from these components. The 850–600 hPa fluxes are separate diagnostics.

```bash
python3 scripts_figures_manuscrit/01_prepare_indices.py \
  --data data --years 1985 2014 --poly 4 --remove-year-mean \
  --ivt-file data/ERA5_IVT_1985_2014_JJAS.nc --out indices_network
```

This example removes the fitted seasonal cycle and each summer's mean, as in the network analysis. It writes `indices_daily_raw.csv`, `indices_daily_anom.csv`, `climatologie_saisonniere.csv` and `qc_report.txt` under `indices_network/`. A complete time series contains 3,660 dates. Standardization and network fitting are subsequent steps.

For the spatial correlations in Figures 7–8, omit `--remove-year-mean` and write the output to a separate directory. Keep both versions of the anomalies. The original batch script uses the same input directory for Figures 3, 7 and 8. To select a different series for a figure, call its script with the appropriate `--indir`.

## Inputs for each figure

Paths are relative to the repository root. The [batch script](make_all_figures.sh) uses the directory names below.

| Figure | Content | Files needed before plotting |
| --- | --- | --- |
| 1 | Study domain and index boxes | `resultats/cache/clim_chirps.nc` |
| 2 | JJAS climatology | Figure 1 input, `resultats/cache/clim_era5.nc` and NOAA OLR or its cached climatology |
| 3 | Spectra and band variance | `resultats_corrige/indices_daily_anom.csv` and `resultats_olrnoaa/indices_daily_anom.csv` for NOAA OLR |
| 4 | Hypotheses | None |
| 5 | Whole-season matrices | Whole-season links and the bootstrap summary produced by Figure 10 |
| 6 | Phase-specific heatmaps | Phase-specific links |
| 7–8 | Spatial correlations | Daily anomalies in `resultats_corrige/`, annual gridded files and NOAA OLR |
| 9 | Phase means | Annual gridded files and NOAA OLR |
| 10 | Strength, lag and bootstrap frequency | Whole-season links, bootstrap frequencies and phase-specific links |

**Gridded data.** Supply `resultats/cache/gridded_YYYY.nc` for each year from 1985 to 2014, with 122 JJAS days in chronological order. Figures 7–9 together use `PR`, `OLR`, `IVTCONV`, `U850`, `V850`, `IVTU`, `IVTV` and `MSL`. The default satellite input is `OLR_NOAA_WestAfrica_JJAS_1985-2014.nc` in the repository root, with the variable `olr`. ERA5 supplies the main network OLR. NOAA supplies the satellite comparison and sensitivity analysis.

**PCMCI+ outputs.** Replace `SECTOR` with `GUINEA`, `SAHEL` or `SAHARA`, and `PHASE` with `onset`, `core` or `retreat`.

| Path | Required columns |
| --- | --- |
| `resultats_corrige/pcmci_boot/links_SECTOR_all_pcmciplus.csv` | `source`, `target`, `lag`, `val`, `graph`, `significant` |
| `resultats_corrige/pcmci_boot/robustness_SECTOR_all_pcmciplus.csv` | `source`, `target`, `lag`, `boot_freq` |
| `resultats_corrige/pcmci_phases/links_SECTOR_PHASE_pcmciplus.csv` | `source`, `target`, `lag`, `val`, `graph`, `significant` |

The manuscript reports Tigramite 5.2.10.1 for PCMCI+. The plotting scripts read the resulting tables directly. The three windows are 1 June–15 July, 16 July–2 September and 3–30 September. They follow the Sahelian season and represent early, middle and late JJAS on the Guinean coast.

## Generate the figure set

Once the inputs above are in place, run both commands from the repository root.

```bash
bash make_all_figures.sh && python3 finalize_figures.py
```

The batch script runs Figure 10 before Figure 5 because Figure 5 reads its bootstrap summary. It writes plots and intermediate tables under `resultats/`, `resultats_fig05/`, `resultats_fig06/` and `resultats_fig10/`. [finalize_figures.py](finalize_figures.py) converts the selected PNGs to `figures_finales/Fig1.tif` through `Fig10.tif`.

Use empty plot directories when rerunning the scripts. The original Bash launcher tolerates exit status 139. Check the log for failures and verify that each plot was written in the current run. Figures 7 and 8 both write `resultats/donnees/Fig7_8_OLR_ERA5_vs_NOAA_corr.csv`. To keep diagnostics for all sectors, copy this table after Figure 7 and again after Figure 8.

Cartopy may download Natural Earth coastlines and borders on first use. For an offline execution check, set `export NO_GEO=1` before plotting. This omits those map features.

## Data sources

- [ERA5 · Copernicus Climate Data Store](https://cds.climate.copernicus.eu/)
- [CHIRPS v2.0 · Climate Hazards Center](https://www.chc.ucsb.edu/data/chirps)
- [TAMSAT · University of Reading](https://www.tamsat.org.uk/)
- [Interpolated daily OLR · NOAA Physical Sciences Laboratory](https://psl.noaa.gov/data/gridded/data.interp_OLR.html)

These providers distribute the source products. Local data preparation is required to match the grids, time coordinates, units and filenames used here.
