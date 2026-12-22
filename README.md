# Lidar canopy strata and plot counts for a forest carbon cruise

How many field plots does a forest carbon inventory need, and how much do lidar canopy-height strata save? This repository answers that for a 3 × 3 km block of bottomland hardwood forest (about 2,200 acres) inside the Dale Bumpers White River National Wildlife Refuge, Arkansas. It uses public USGS 3DEP lidar and Forest Service FIA plots.

Project page: https://sandy9687.github.io/projects/lidar-cruise-design/

This is a design study, not a carbon estimate for the refuge. FIA's public plot coordinates are deliberately offset, so the height-to-carbon link comes from FIA plots across the Delta, and carbon on each 30 m cell is simulated from that link and its scatter.

## Results

**Lidar**
- 87.5 million first returns, 9.7 per square metre.
- Survey ground points sit within 1 mm of the USGS 1 m ground model on average.
- 2,171 forest acres; median 95th-percentile canopy height 28.5 m.

**Height-carbon model**
- 212 single-condition Delta FIA plots, measured 2021 to 2025.
- ln C = −4.72 + 2.56 ln H; R² = 0.76 on the log scale; residual SD 0.485.

**Plots for ±10% at 90% confidence**

| Design | Plots |
|---|---|
| Simple random | 104 |
| 3 lidar strata | 81 |
| 4 lidar strata | 78 |
| 5 lidar strata | 76 |

The range over 20 seeds is 98 to 108 for simple random and 74 to 81 for 4 strata.

**Simulation check (2,000 cruises per design)**
- About 91% of cruises sized by the formula land within 10% of the true mean.
- Only about 59% report ±10% from their own plots, so a real cruise needs a margin over the formula.

## Method

1. **Find the lidar.** Look up the USGS work unit (AR_Eastern_9_D23, QL1, leaf-off, December 2023 to February 2024) and read only the needed octree nodes from the USGS public lidar bucket in Entwine Point Tile format (`ept_reader.py`).
2. **Build the canopy grid.** Make a 1 m canopy height model from first returns over the USGS 1 m DEM, then 30 m cells with P95 height and canopy cover.
3. **Fit height to carbon.** Use FIA top height (the tallest 40 trees per acre) against live-tree carbon, fitted on a log-log scale.
4. **Simulate cell carbon and set strata.** Simulate carbon for each cell from the fitted curve and its scatter. Place stratum boundaries with the Dalenius-Hodges cumulative √f rule.
5. **Size and test the cruise.** Use the standard plot-count formulas with Neyman allocation, then run a Monte Carlo test of each design.

## Run it

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace cruise_design.ipynb
```

The first run downloads about 1.5 GB of lidar into `data/raw/` (ignored by git). Everything is public and needs no login.

## Data sources

- USGS 3D Elevation Program lidar (Entwine Point Tiles on AWS) and 1 m DEM.
- USFS FIA DataMart, Arkansas.
- USFWS FWS Interest boundaries.
