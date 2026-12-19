# global-urban-fire-response

[![Code License: MIT](https://img.shields.io/badge/Code%20License-MIT-blue.svg)](LICENSE)
[![Data License: CC BY 4.0](https://img.shields.io/badge/Derived%20Data-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](requirements.txt)

Reproducible Python pipeline, derived analytical datasets, MILP solver kit, and standalone Source Data workbooks.

---

## Repository Structure

```text
global-urban-fire-response/
├── README.md                  # Repository setup and reproduction guide
├── LICENSE                    # MIT (code) + CC BY 4.0 (derived data & Source Data)
├── requirements.txt           # Tested Python 3.10+ dependencies
├── .env.example               # Template for optional API credentials
├── reproduce_figures.py       # One-command reproduction of all figures & Source Data workbooks
├── Source_Data/               # Machine-readable Excel Source Data (11 workbooks, 106 worksheets)
├── data/
│   ├── README.md              # Data manifest, upstream sources & API query notes
│   ├── raw/natural_earth/     # Public-domain 110 m world basemap
│   └── processed/             # Derived city-level parquet table & urban boundary geopackage
├── outputs/
│   └── tables/                # 91 derived analytical CSV tables
├── cloud_milp/
│   ├── README.md              # Exact-pixel MILP solver kit & optimality logs
│   ├── build_master.py        # Master table builder
│   ├── verify_results.py      # SHA-256 & consistency verifier
│   ├── kit/                   # Core routing, MILP formulation, validation & parallel runner
│   └── solver_logs/           # Audited primal–dual solver logs
└── scripts/
    ├── README.md              # Stage-by-stage script index
    ├── plot_style_nature.py   # Shared plotting stylesheet
    ├── step*.py               # Stage 1: Data ingestion, fusion & API query templates
    ├── r2_*.py / r3_*.py      # Stages 2–3: Routing, selection bounds, econometrics & traffic
    ├── r4_*.py                # Stages 4–5: Dispatch models, equity & stateful replay
    └── a1_*.py                # Stage 6: Main & Extended Data figure scripts
```

---

## Requirements & Installation

- **OS**: macOS 14+ or Ubuntu 22.04 LTS (`x86_64`)
- **Python**: `3.10` or `3.11`
- **Core packages**: `numpy`, `pandas`, `scipy` (HiGHS MILP solver), `geopandas`, `shapely`, `pyproj`, `rasterio`, `duckdb`, `statsmodels`, `scikit-learn`, `matplotlib`, `openpyxl`

```bash
git clone https://github.com/HTZ2025/global-urban-fire-response.git
cd global-urban-fire-response

python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

---

## Quickstart

Run all figure scripts and regenerate all 11 Excel Source Data workbooks (~20–60 s on a standard CPU laptop):

```bash
python reproduce_figures.py
```

Or run subsets individually:

```bash
python reproduce_figures.py --main   # Main Figs. 1–6 -> outputs/figures_a1/
python reproduce_figures.py --ed     # Extended Data Figs. 1–5 -> outputs/figures_a1/
python reproduce_figures.py --supp   # Supplementary Figs. S1–S6 + Source_Data/*.xlsx
```

---

## Documentation

- **Script execution index**: [`scripts/README.md`](scripts/README.md)
- **Upstream data sources & API templates**: [`data/README.md`](data/README.md)
- **Exact-pixel MILP solver kit**: [`cloud_milp/README.md`](cloud_milp/README.md)

---

## Optional Commercial API Re-queries

Raw commercial API payloads and developer credentials are not included in this repository. To run the optional Chinese mapping query templates (`scripts/step2_01_fetch_china_amap_fire_stations.py` and `scripts/step5d_02_china_baidu_speed_validation.py`), copy `.env.example` to `.env` and set your own `AMAP_KEY` and `BAIDU_AK`.

---

## Licence

- **Source code**: [MIT License](LICENSE)
- **Derived datasets & Source Data**: [CC BY 4.0](LICENSE)
