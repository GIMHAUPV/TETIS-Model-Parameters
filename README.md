# TETIS-Model-Parameters

Repository for generating distributed parameter maps for the **TETIS hydrological model**, including GIS preprocessing, terrain analysis, soil and land-use parameterization, hydraulic property estimation, and calibration support tools.

## Soil hydraulic parameters

Soil property rasters prepared as a basis for estimating the spatial parameters of the TETIS model (**AWC** and **Ks**) in the Júcar River Basin District (Spain).

The following variables are included:

- **FC**: Field Capacity
- **WP**: Permanent Wilting Point
- **Ksat**: Saturated Hydraulic Conductivity

### Sources

| Product | Reference | Depths | FC | WP |
|---|---|---|---|---|
| EU-SoilHydroGrids v1.0 | Tóth et al. (2017) | 0, 5, 15, 30, 60, 100 and 200 cm (layers `sl1`–`sl7`) | −330 cm (33 kPa) | −15,000 cm (1500 kPa) |
| HiHydroSoil v2.0 | Simons et al. (2020) | Intervals: 0–5, 5–15, 15–30, 30–60, 60–100 and 100–200 cm | pF 2 (−100 cm, ≈10 kPa) | pF 4.2 (−16,000 cm) |

EU-SoilHydroGrids files are identified by the `_SoilGrids` suffix.
HiHydroSoil files are identified by the `_HiHydroSoil` suffix.

### Processing

The original products (250 m) were only:

1. Reprojected to ETRS89 / UTM zone 30N (EPSG:25830).
2. Clipped to the study area.
3. Resampled to 200 m.

> **Note:** No scale factors or unit conversions were applied. Values retain the original encoding of each source, so the factors below must be applied before use.

### Scale factors

| Product | Factor | FC and WP | Ksat |
|---|---|---|---|
| EU-SoilHydroGrids | × 0.01 | cm³/cm³ | cm/day |
| HiHydroSoil | × 0.0001 | m³/m³ | cm/day |

### Grid

- **Dimensions:** 1500 × 1650 cells
- **Cell size:** 200 m
- **CRS:** ETRS89 / UTM zone 30N (EPSG:25830)
- **Cells outside the study area:** `0` (`−9999` for EU-SoilHydroGrids Ksat)
