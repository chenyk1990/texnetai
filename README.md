# TexNet-AI

### The continuously updated AI catalog for Texas

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange)
![Catalog](https://img.shields.io/badge/Catalog-2024--2025-blue)
![Project](https://img.shields.io/badge/Project-Continuously%20Updated-brightgreen)

**AI-enhanced earthquake monitoring · Open scientific data · Reproducible seismology**

## Overview

**TexNet-AI** is an AI-enhanced earthquake catalog developed to improve the detection and characterization of seismicity in Texas using continuous seismic observations from the [Texas Seismological Network (TexNet)](https://www.beg.utexas.edu/texnet-cisr).

By integrating advanced deep-learning phase identification with established earthquake association, hypocenter determination, and magnitude estimation, TexNet-AI extends the sensitivity of regional seismic networks toward microearthquake-scale monitoring. The catalog provides a substantially expanded observational record for investigating earthquake triggering, active fault systems, induced seismicity, and regional seismic hazards.

This repository is designed as a long-term scientific resource, combining earthquake catalogs, reproducible analysis notebooks, and complementary geological and geophysical datasets. The initial release covers the complete calendar years **2024 and 2025**, with subsequent catalogs intended to be routinely maintained and released.

Companion manuscript: **TexNet-AI: the continuously updated AI catalog for Texas**.

## Highlights

- **Enhanced detection:** recovery of large populations of small earthquakes that are absent from routine public catalogs.
- **Regional monitoring:** AI-based processing of existing seismic network observations, without requiring a dedicated dense temporary array throughout the study region.
- **Continuous catalog development:** annual datasets with documented versions, processing configurations, and release histories.
- **Reproducible research:** Jupyter notebooks for catalog visualization, statistical analysis, and publication-quality figures.
- **Integrated geoscience datasets:** fault traces, seismic station inventories, structural province boundaries, and planned subsurface velocity models.
- **Scientific interoperability:** transparent data formats and workflows compatible with common Python-based seismological and geospatial tools.

## Initial scientific results

The initial 2024–2025 analysis focuses on the Delaware and Midland basins of West Texas. Within the Delaware Basin study boundary, the AI-enhanced catalog provides the following improvements relative to the public TexNet catalog:

| Metric | 2024 | 2025 |
| --- | ---: | ---: |
| TexNet-AI events (all reported magnitudes) | 177,339 | 177,863 |
| Public TexNet events (all reported magnitudes) | 4,107 | 5,829 |
| TexNet-AI events (M ≥ 0) | 107,784 | 93,698 |
| Public TexNet events (M ≥ 0) | 4,104 | 5,668 |
| AI/public count ratio (M ≥ 0) | 26.3× | 16.5× |

The combined Delaware Basin AI catalog contains **355,202 earthquakes**. The initial study adopts a magnitude of completeness of approximately **0.2** for TexNet-AI and **1.5** for the public catalog; completeness varies with region, time, and network configuration and should be evaluated for each application. The larger event population also enables substantially smaller formal sampling uncertainties in monthly Gutenberg–Richter *b*-value estimates.

These statistics refer to the study-specific spatial and temporal selections, not statewide catalog totals. Catalog count ratios are not independent detection-recall measurements.

## Monitoring workflow

```mermaid
flowchart LR
    A[Continuous seismic waveforms] --> B[EQCCT P/S phase picking]
    B --> C[SeisComP phase association]
    C --> D[LOCSAT initial location]
    D --> E[NonLinLoc location refinement]
    E --> F[TexNet local magnitude]
    F --> G[TexNet-AI catalog]
```

The workflow builds on the EarthQuake Compact Convolutional Transformer (EQCCT), SeisComP-based phase association, travel-time-based earthquake location, regional velocity models, and the TexNet local magnitude scale. Operational developments such as SCMLPick support integration of AI phase picking into real-time monitoring. Catalog-specific processing modes and parameters should be documented with each release.

## Repository structure

The following is the recommended repository layout. Individual files and directories will become available as datasets and notebooks are released.

```text
texnetai/
├── README.md
├── LICENSE
├── CITATION.cff
├── CHANGELOG.md
├── requirements.txt
├── catalogs/
│   ├── README.md
│   ├── 2024/
│   └── 2025/
├── notebooks/
│   ├── visualization/
│   │   ├── 01_catalog_maps.ipynb
│   │   ├── 02_magnitude_frequency.ipynb
│   │   ├── 03_temporal_evolution.ipynb
│   │   └── 04_depth_and_faults.ipynb
│   ├── analysis/
│   │   ├── 01_catalog_comparison.ipynb
│   │   ├── 02_magnitude_completeness.ipynb
│   │   ├── 03_bvalue_analysis.ipynb
│   │   ├── 04_spatial_occurrence.ipynb
│   │   └── 05_station_coverage.ipynb
│   └── paper/
│       ├── Permian_AI_Public_2024_2025_CISR_FAULTS_OCCURRENCE_small.ipynb
│       └── Permian_AI_Public_2024_2025_CISR_FAULTS_OCCURRENCE-Midland_small.ipynb
├── data/
│   ├── faults/
│   ├── stations/
│   ├── boundaries/
│   ├── velocity_models/
│   └── reference_catalogs/
├── src/
├── figures/
├── docs/
└── tests/
```

## Earthquake catalogs

### Access and releases

The planned release organization is:

| Dataset | Coverage | Release plan |
| --- | --- | --- |
| TexNet-AI 2024 | 2024-01-01 to 2024-12-31 | Initial release |
| TexNet-AI 2025 | 2025-01-01 to 2025-12-31 | Initial release |
| Subsequent catalogs | Later observation periods | Routine updates |

Catalog files should be distributed through the repository or its GitHub Releases page. Large datasets may be hosted in an external archival repository with download links and persistent identifiers documented here. See the release notes for actual availability, geographic coverage, processing dates, and version information.

### Catalog format

CSV is the recommended primary exchange format, with optional Parquet or QuakeML distributions. The following is the proposed core schema; consult the data dictionary accompanying each release for actual field names and definitions.

| Field | Description | Unit / format |
| --- | --- | --- |
| `event_id` | Unique event identifier within the documented catalog namespace | String |
| `origin_time` | Earthquake origin time | ISO 8601, UTC |
| `latitude` | Epicentral latitude | Decimal degrees |
| `longitude` | Epicentral longitude | Decimal degrees |
| `depth_km` | Hypocentral depth relative to the documented datum | km |
| `magnitude` | Reported earthquake magnitude | Dimensionless |
| `magnitude_type` | Magnitude scale, typically local magnitude | String |

Additional fields may include phase counts, azimuthal gap, travel-time residuals, location uncertainties, processing status, and event provenance when available. Missing quality information should not be interpreted as zero uncertainty.

## Getting started

Clone or download this repository from its GitHub page, then open a terminal in the repository root. A Python 3.10+ environment is recommended.

```bash
conda create -n texnetai python=3.11 -y
conda activate texnetai
python -m pip install numpy pandas scipy matplotlib geopandas shapely pyproj jupyterlab
jupyter lab
```

Once a tested `requirements.txt` is included, use `python -m pip install -r requirements.txt` to reproduce the documented environment. Download the desired catalog release and supporting datasets, and configure the paths in the notebook's first cell before running it. Basic catalog analysis does not require a GPU.

### Quick example: visualize an earthquake catalog

The example below assumes the proposed CSV schema. Set `CATALOG` to the actual downloaded file and adjust column names if required by its data dictionary.

```python
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt

CATALOG = Path("catalogs/2024/texnetai_2024.csv")
eq = pd.read_csv(CATALOG, parse_dates=["origin_time"])
eq = eq.dropna(subset=["longitude", "latitude", "magnitude"])

fig, ax = plt.subplots(figsize=(8, 6), constrained_layout=True)
sc = ax.scatter(eq.longitude, eq.latitude, c=eq.magnitude,
                s=2, cmap="viridis", alpha=0.7, rasterized=True)
fig.colorbar(sc, ax=ax, label="Magnitude")
ax.set(xlabel="Longitude (°)", ylabel="Latitude (°)",
       title="TexNet-AI earthquake catalog — 2024")
plt.show()
```

## Reproducible notebooks

The notebook collection is organized around three complementary purposes. The table describes the intended collection, including planned standalone notebooks.

| Notebook topic | Scientific purpose |
| --- | --- |
| Catalog maps | Annual and monthly epicenter maps, magnitude and depth visualization |
| Magnitude–frequency distributions | Incremental and cumulative distributions, detection gains at common magnitude thresholds |
| Temporal evolution | Daily, weekly, and monthly earthquake occurrence |
| Depth and fault overlays | Hypocentral distributions and geological context |
| Catalog comparison | Consistent spatial, temporal, and magnitude selections across AI and public catalogs |
| Magnitude completeness | Completeness estimation, sensitivity analysis, and uncertainty assessment |
| *b*-value analysis | Maximum-likelihood estimation and formal sampling uncertainty |
| Spatial occurrence | Gridded seismicity density, persistent clusters, and emerging activity |
| Station coverage | Network changes and their relationship to catalog quality |
| Paper reproduction | Delaware and Midland Basin analyses and manuscript figure generation |

Notebooks should use relative paths, explicit analysis parameters, consistent geographic selections, and documented output directories. Publication figures should be exported in high-resolution PNG and vector PDF formats where appropriate. The paper-reproduction notebooks preserve the analysis workflow associated with the companion manuscript.

## Supporting datasets

| Dataset | Intended use | Availability / provenance |
| --- | --- | --- |
| Shallow and basement-rooted fault traces | Geological overlays and fault–seismicity relationships | Subject to source permissions; TexNet–CISR datasets |
| Seismic station inventories | Station geometry, network evolution, and coverage analysis | Documented station metadata snapshots |
| Basin and structural province boundaries | Consistent regional selections | EIA structural province datasets and other documented sources |
| Public earthquake catalogs | Reference comparisons and benchmarking | [TexNet earthquake catalog](https://catalog.texnet.beg.utexas.edu/) |
| Regional velocity models | Hypocenter determination, travel-time modeling, and subsurface characterization | Planned future addition, subject to availability |

Each supporting dataset should include its original source, version, coordinate reference system, applicable license, and relevant citation. Third-party datasets that cannot be redistributed will be referenced through their original access locations.

## Scientific implications and applications

TexNet-AI is intended to support a broad range of research and monitoring applications:

| Application | Scientific opportunity |
| --- | --- |
| Induced seismicity | Characterize the spatial and temporal evolution of earthquake activity associated with subsurface operations |
| Active fault characterization | Delineate seismicity lineaments and investigate relationships with mapped and previously unresolved structures |
| Statistical seismology | Improve the sampling precision and temporal resolution of magnitude–frequency statistics |
| Earthquake triggering | Investigate clustering, migration, and interactions between earthquake sequences |
| Seismic imaging | Provide additional event locations and, where separately available, phase observations for tomography and structural imaging |
| Network optimization | Evaluate how station density and geometry influence detection and location quality |
| Hazard assessment | Improve the observational basis for long-term seismicity characterization and risk-management research |
| AI benchmarking | Support evaluation of earthquake detection, phase association, and catalog construction methods |

## Scientific considerations

- **Completeness is not uniform.** Evaluate magnitude of completeness for the region and time interval of interest before comparing earthquake rates or estimating *b*-values.
- **Detection and location quality are distinct.** More detected events do not necessarily imply more accurate hypocenters. Consider station geometry, velocity-model uncertainty, and available quality metrics.
- **Catalogs may evolve.** Events, locations, and magnitudes may be revised as processing methods and quality-control procedures improve.
- **Geological proximity is not causality.** Spatial agreement between earthquakes and mapped faults does not independently establish fault activation or an induced-seismicity mechanism.
- **Research use.** TexNet-AI is a scientific data product and is not a substitute for official earthquake notifications or emergency guidance.

## Updates, versioning, and reproducibility

The project aims to maintain and publish subsequent catalogs routinely. A recommended release identifier is `vYYYY.N`, where `YYYY` identifies the observation year and `N` identifies the revision. Each release should document the observation interval, geographic coverage, processing version, magnitude scale, quality-control procedures, known limitations, and changes from previous versions. Immutable archived releases and checksums are encouraged for reproducible research.

When using TexNet-AI in a publication, record the exact catalog version, spatial boundary, time interval, magnitude threshold, and notebook or code revision. Consult `CHANGELOG.md` once available for release-specific changes.

## Citation

If you use TexNet-AI, please cite the companion manuscript and the specific catalog release used in your analysis. The final author list, publication year, journal, DOI, and dataset DOI will be added when available.

> TexNet-AI: the continuously updated AI catalog for Texas. Companion manuscript and associated earthquake catalog releases.

Machine-readable citation metadata will be provided in `CITATION.cff`. Please also cite the original sources of any supporting geological or geophysical datasets used in your work.

## Related resources

- [Texas Seismological Network (TexNet) and CISR](https://www.beg.utexas.edu/texnet-cisr)
- [Public TexNet earthquake catalog](https://catalog.texnet.beg.utexas.edu/)
- [SeisComP documentation](https://www.seiscomp.de/)
- NonLinLoc — nonlinear probabilistic earthquake location software.
- [SCMLPick publication](https://doi.org/10.1785/0220250368)

## Contributing and feedback

Scientific feedback, reproducibility reports, notebook improvements, and suggestions for additional datasets are welcome. Use GitHub Issues to report problems or propose enhancements. When reporting a catalog discrepancy, include the release version, event identifier or origin time, and a description of the issue. Contributions should preserve dataset provenance and document changes to scientific processing assumptions.

## License and data usage

The applicable software and data licenses will be specified in the repository and individual dataset release documentation. Third-party datasets retain their original licensing and attribution requirements. Public accessibility does not by itself imply unrestricted redistribution rights.

## Acknowledgments

TexNet-AI builds on the seismic monitoring infrastructure, scientific research, and technical expertise of the Texas Seismological Network (TexNet), the Center for Integrated Seismicity Research (CISR), and the Bureau of Economic Geology at The University of Texas at Austin. We acknowledge the researchers, analysts, engineers, and collaborating seismic networks whose observations and developments support regional earthquake monitoring.

---

**TexNet-AI — expanding the observational frontier of regional earthquake monitoring through artificial intelligence.**
