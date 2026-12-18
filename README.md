# Horizon-Aware Online Conformal Calibration for Multi-Step Traffic Forecasting

Code and results for the article

> T. K. T. Pham, D. A. Dewi, and Q.-D. L. Tran, "Horizon-Aware Online Conformal Calibration for Multi-Step Probabilistic Traffic Forecasting Under Regime Shift", submitted to the *International Journal of Intelligent Engineering and Systems* (INASS), 2027.

A single script trains a compact spatio-temporal mixture density network (ST-MDN, 14,481 weights) with five seeds (42 to 46) on PeMS04 and PeMS08. It then runs ten interval calibrators on the frozen forecasts, at 15, 30 and 60 minute horizons and a nominal coverage of 90%:

- Raw-MDN
- Global-SCP
- H-SCP
- H-CQR
- Conformal-P
- DtACI-h
- N-ACI
- H-ACI-NoClamp
- H-ACI
- H-ACI-Joint

The zone-scoped tracker H-ACI-Local is evaluated in a separate localized-incident test.

Every online method sees each outcome only h steps after the forecast was issued, which is the delayed feedback that H-ACI is designed for.

## Repository layout

```text
.
├── run_IJIES_multistep_forecast.py      # training, calibration, stress tests, tables and figures
├── requirements.txt
├── data/                                # PeMS04 / PeMS08 files go here (not tracked, see below)
├── results/
│   ├── ijies2027_multistep_results.json # full five-seed results used in the article
│   └── ijies2027_tables.md              # the same results as Markdown tables
├── figures/
│   ├── fig1_haci_architecture.png       # article Fig. 1
│   ├── make_fig1_haci_architecture.py   # draws Fig. 1
│   ├── editable_h_aci_system_architecture_diagram.drawio
│   ├── fig2_horizon_calibration.png     # supplementary (not in the article)
│   ├── fig3_regime_shift_trace.png      # article Fig. 2
│   ├── fig4_local_incident_dilution.png # article Fig. 3
│   └── fig5_gamma_sensitivity.png       # article Fig. 4
├── CITATION.cff
└── LICENSE
```

## Installation

Python 3.9 or later.

```bash
pip install -r requirements.txt
# NVIDIA GPU (optional): install the CUDA build of PyTorch instead, for example
pip install torch --index-url https://download.pytorch.org/whl/cu121
```

## Data

The script uses the public PeMS04 and PeMS08 benchmark archives (Caltrans PeMS flow with road-distance edge lists), hosted on Zenodo (doi: 10.5281/zenodo.7816008). They are not stored in this repository.

- **Automatic:** add `--auto-download` and the four files are fetched into `./data/`.
- **Manual:** download these files into `./data/`:
  - `https://zenodo.org/records/7816008/files/PEMS04.npz?download=1`
  - `https://zenodo.org/records/7816008/files/PEMS04.csv?download=1`
  - `https://zenodo.org/records/7816008/files/PEMS08.npz?download=1`
  - `https://zenodo.org/records/7816008/files/PEMS08.csv?download=1`

## Reproducing the article

```bash
python run_IJIES_multistep_forecast.py --data-dir ./data --seeds 5 --auto-download
```

The defaults match the article:

- `--epochs 20`
- `--batch-size 64`
- `--gamma0 0.04`
- `--base-seed 42`
- `--datasets pems04 pems08`

The run takes about 12 to 13 minutes on an NVIDIA RTX 3060 (12 GB). It writes:

- the results JSON and Markdown tables to `./results/`
- the figures as PDF to `./figures/`

Use `--out-dir` and `--fig-dir` to keep a new run apart from the shipped results.

**Quick check without the data.** This runs the whole pipeline on a synthetic network. It took about 90 s on a two-core CPU.

```bash
python run_IJIES_multistep_forecast.py --synthetic --datasets pems08 --seeds 1 --epochs 1 \
    --device cpu --out-dir ./results_smoke --fig-dir ./figures_smoke
```

The synthetic numbers are for testing the code only and are not the article's results.

## Where each result in the article comes from

| Article | Source in this repository |
| :--- | :--- |
| Fig. 1 | `figures/fig1_haci_architecture.png`, drawn by `figures/make_fig1_haci_architecture.py` |
| Table 1 | `results/ijies2027_tables.md`, Table 1 |
| Table 2, recorded weeks | Table 2A, columns Min-24h, jitter and AFR |
| Table 2, shock | Table 2B |
| Table 3 | Table 2C (localized 15-station incident) |
| Fig. 2 | `figures/fig3_regime_shift_trace.png` |
| Fig. 3 | `figures/fig4_local_incident_dilution.png` |
| Fig. 4 and Section 4.4 sweep | `figures/fig5_gamma_sensitivity.png` and Table 3 of `ijies2027_tables.md` |
| Section 4.4 diagnostics | Diagnostics block of `ijies2027_tables.md`: residual autocorrelation, clip and clamp rates, latency and calibration overhead |

All values in the article are five-seed means (and standard deviations) read from `results/ijies2027_multistep_results.json`.

## Notes

- **Leakage control.**
  - Splits are chronological, 60/20/20, with 12-step buffers.
  - Network weights and normalization use the training split only.
  - Conformal scores and the alarm threshold use the calibration split only.
- **Stress tests.** The four-day global shock and the two-day 15-station incident are synthetic perturbations of the test stream. They are passed through the frozen model and are not recorded incidents.
- **Wilcoxon tests.** The script reports Wilcoxon tests on daily blocks pooled across seeds. The seeds share the same test days, so these blocks are not independent, and the article does not use these p-values.
- **H-ACI-Local sectors.** In the incident test, the H-ACI-Local sector is the incident corridor itself (a breadth-first-search cluster around the highest-degree station). The recovery it shows is therefore a best case for a known sector.
- **Latency.** BLAS and OpenMP are pinned to one thread for CPU latency profiling, so CPU timings are single-thread figures.

## Citation

See `CITATION.cff`. A full reference will be added once the article is published.

## License

MIT, see `LICENSE`. The PeMS data keep the terms of their original Zenodo record.
