# Agro-Climatic Drought, Soil Moisture, and Vegetation Dynamics in Shijiazhuang (2015–2024)

## Abstract



Shijiazhuang lies in the core of the North China Plain. It relies heavily on a winter wheat and summer maize rotation. This study evaluates ten years of drought, soil moisture, and vegetation dynamics (2015–2024). Using Google Earth Engine, we combined ERA5-Land reanalysis, MODIS NDVI, and CHIRPS rainfall. ERA5-Land precipitation agreed closely with CHIRPS ($r = 0.952$, bias $= +1.80\text{ mm}$, RMSE $= 21.39\text{ mm}$). Across the decade, annual rainfall averaged **631.0 mm**, while annual water deficit averaged **1,302.3 mm**. Winter wheat faced severe water stress (**84.04%** deficit-to-PET ratio). By contrast, summer maize experienced much milder stress (**25.43%**). Seasonal Mann-Kendall tests showed no significant trend in climate or soil moisture. However, NDVI increased significantly ($Z = 5.448$, $p < 0.0001$). Extreme-year comparison identified 2019 as the driest year (**446.87 mm**) and 2021 as the wettest (**860.48 mm**). Between 2019 and 2021, water deficit fell by **39.79%**, whereas mean NDVI rose by **4.60%**.

---

## 1. Introduction



The North China Plain is one of China's main grain baskets. Winter wheat and summer maize dominate its cropping system. Together, they support national food security under tight water limits. However, rising evaporative demand and erratic rainfall threaten yields.

Previous studies show that climate extremes affect wheat and maize differently (Li & Lei, 2022). Mean climate shifts often drive long-term vegetation changes in this region. Irrigation and cultivar upgrades also buffer some dry spells. Still, groundwater depletion makes rain-deficit tracking essential.

Multi-sensor earth observation helps bridge station gaps. Reanalysis products like ERA5-Land provide consistent water-balance variables (C3S, 2019). Satellite rainfall datasets such as CHIRPS offer independent validation (Funk et al., 2015). Meanwhile, MODIS NDVI tracks canopy greenness across crop cycles (Didan, 2021). Topographic and land-cover layers also anchor regional context (Farr et al., 2007; Zanaga et al., 2022).

This study focuses on Shijiazhuang Prefecture in Hebei Province from 2015 to 2024.

### Research Objectives

- Validate ERA5-Land precipitation against CHIRPS across 120 monthly steps.
- Quantify annual and seasonal water deficits, aridity, and soil moisture across crop stages.
- Test long-term Mann-Kendall trends and seasonal climate–NDVI relationships.
- Map spatial contrasts between the driest year (2019) and wettest year (2021).

---

## 2. Materials and Methods

### 2.1 Study Area and Datasets

Shijiazhuang spans elevation from **0 m** in the east to **2,000 m** in the west. Cropland and built-up areas cover the plain, while forest and grassland occupy the uplands (Figure 1).

| # | Dataset / Source | Asset / Product ID | Spatial Resolution | Temporal Resolution & Period | Primary Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | ERA5-Land | `ECMWF/ERA5_LAND/MONTHLY_AGGR` | ~11,132 m (`scale=11132`) | Monthly (2015–2024; 120 months) | Core climate, drought, soil moisture & crop-season analysis |
| 1 | MODIS NDVI | `MODIS/061/MOD13Q1` (NDVI) | 250 m (`scale=250`) | 16-day, aggregated monthly (2015–2024) | Vegetation greenness, MK trends & spatial contrast |
| 2 | CHIRPS | `UCSB-CHG/CHIRPS/PENTAD` | ~5,566 m (`scale=5566`) | Pentad (5-day), aggregated monthly (2015–2024) | Independent rainfall validation vs. ERA5-Land |
| 3 | Administrative Boundaries | `FAO/GAUL/2015/level2` (deprecated) | Vector polygon (`ADM2_NAME = Shijiazhuang`) | Static reference layer | Clipping, zonal statistics & map framing |
| 4 | SRTM DEM | `USGS/SRTMGL1_003` | ~30 m (clipped to ROI) | Static elevation product | Topographic context map |
| 5 | ESA WorldCover | `ESA/WorldCover/v200` | 10 m (clipped to ROI) | Epoch map (`.first()`) | Land cover context map |

![Figure 1: Study area context, DEM, and land cover](fig1_study_area_dem_lulc.png)
*Figure 1. Shijiazhuang study area in (a) China and (b) Hebei Province, (c) SRTM elevation, and (d) ESA WorldCover land cover.*

### 2.2 Processing, Validation, and Crop Seasons

We extracted zonal means inside the Shijiazhuang boundary. Temperature was converted from Kelvin to Celsius. Precipitation and absolute potential evapotranspiration (PET) were converted to millimeters. Water deficit was computed as $\text{PET} - \text{Precipitation}$. Aridity index (AI) was defined as $\text{Precipitation} / \text{PET}$.

Months were grouped by local rotation stages. June was tagged as **Winter Wheat / Summer Maize** (transition). October through May was tagged as **Winter Wheat**. July through September was tagged as **Summer Maize**.

MODIS 16-day NDVI (scaled by **0.0001**) and CHIRPS pentad rainfall were aggregated to monthly series. All **120** merged rows passed QA/QC with zero missing values. ERA5-Land rainfall was evaluated against CHIRPS using Pearson $r$, mean bias, and RMSE.

### 2.3 Trend, Correlation, and Extreme-Year Analysis

We applied original and seasonal Mann-Kendall tests (`period=12`) using `pymannkendall`. Pearson and Spearman correlations were calculated across six core variables. Ordinary least squares (OLS) regressions were fitted overall and by crop season. Finally, we compared the driest year (**2019**) and wettest year (**2021**) using annual totals, anomalies, and spatial maps.

---

## 3. Results

### 3.1 Rainfall Validation and Annual Water Balance

ERA5-Land rainfall matched CHIRPS closely ($r = 0.952$). Mean bias was **+1.80 mm**, and RMSE was **21.39 mm**. Across 2015–2024, annual precipitation ranged from **446.87 mm** (2019) to **860.48 mm** (2021). Annual water deficit ranged from **997.33 mm** (2021) to **1,656.32 mm** (2019).

| year | Temp_C_mean | Precip_mm_sum | PET_mm_sum | Deficit_mm_sum | AI_mean | Soil_Moisture_mean | NDVI_mean |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 2015 | 12.982 | 628.16 | 1958.34 | 1330.18 | 0.416 | 0.242 | 0.406 |
| 2016 | 13.024 | 801.40 | 1847.55 | 1046.15 | 0.438 | 0.273 | 0.419 |
| 2017 | 13.327 | 544.63 | 1974.08 | 1429.46 | 0.281 | 0.250 | 0.424 |
| 2018 | 13.045 | 507.23 | 1931.33 | 1424.09 | 0.228 | 0.226 | 0.414 |
| 2019 | 13.490 | 446.87 | 2103.19 | 1656.32 | 0.192 | 0.203 | 0.413 |
| 2020 | 12.949 | 660.59 | 1892.32 | 1231.72 | 0.342 | 0.242 | 0.436 |
| 2021 | 13.123 | 860.48 | 1857.81 | 997.33 | 0.508 | 0.273 | 0.432 |
| 2022 | 12.815 | 662.72 | 1886.73 | 1224.01 | 0.339 | 0.266 | 0.444 |
| 2023 | 13.394 | 616.01 | 1965.20 | 1349.19 | 0.297 | 0.239 | 0.434 |
| 2024 | 13.815 | 581.53 | 1915.72 | 1334.20 | 0.305 | 0.252 | 0.459 |

**Table 2B. Extreme-Year Comparison (2019 vs. 2021)**

| Metric | 2019 (Driest) | 2021 (Wettest) | Diff (2021 - 2019) | % Change vs. 2019 |
| :--- | :---: | :---: | :---: | :---: |
| `temp_c_mean` (°C) | 13.490 | 13.123 | -0.367 | -2.72% |
| `precip_mm_sum` (mm) | 446.872 | 860.481 | +413.609 | +92.56% |
| `pet_mm_sum` (mm) | 2103.194 | 1857.808 | -245.386 | -11.67% |
| `water_deficit_mm_sum` (mm) | 1656.322 | 997.327 | -658.995 | -39.79% |
| `aridity_index_mean` | 0.192 | 0.508 | +0.316 | +164.58% |
| `soil_moisture_mean` (m³/m³) | 0.203 | 0.273 | +0.070 | +34.48% |
| `ndvi_mean` | 0.413 | 0.432 | +0.019 | +4.60% |



![Figure 2: Multivariable monthly time series (2015–2024)](fig2_multivariable_timeseries_2015_2024.png)
*Figure 2. Monthly precipitation, PET, layer-1 soil moisture, and MODIS NDVI from 2015 to 2024, with 2019 and 2021 shaded.*




![Figure 4: Annual precipitation, water deficit, and anomalies](fig4_annual_water_balance_anomaly.png)
*Figure 4. Annual precipitation and water deficit totals (a) and anomalies relative to the 2015–2024 mean (b).*

### 3.2 Crop-Stage Water Balance and Climatology

Crop seasons showed sharp contrasts in moisture supply (Table 3, Figure 3). Winter wheat accumulated **1,746.55 mm** of rain against **10,945.86 mm** of PET (**84.04%** deficit). Summer maize received **4,052.22 mm** of rain against **5,433.77 mm** of PET (**25.43%** deficit). Transition months recorded an **82.70%** deficit.

| season | n_months | precip_mm | pet_mm | water_deficit_mm | temp_c | aridity_index | volumetric_soil_water_layer_1 | ndvi | deficit_pct |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Winter Wheat | 80 | 1746.55 | 10945.86 | 9199.32 | 7.540 | 0.191 | 0.238 | 0.341 | 84.04 |
| Summer Maize | 30 | 4052.22 | 5433.77 | 1381.55 | 24.017 | 0.771 | 0.291 | 0.642 | 25.43 |
| Winter Wheat / Summer Maize | 10 | 510.86 | 2952.63 | 2441.77 | 25.987 | 0.178 | 0.182 | 0.485 | 82.70 |


![Figure 3: Seasonal climatology and crop calendar](fig3_seasonal_climatology_crop_calendar.png)
*Figure 3. Monthly water balance with crop bands (a) and temperature versus layer-1 soil moisture climatology (b).*

### 3.3 Trends, Correlations, and Regressions

Original Mann-Kendall tests found no significant trend for any variable ($p > 0.12$). After removing seasonality, NDVI showed a strong upward trend ($Z = 5.448$, $p < 0.0001$, slope $= 0.00516\text{/month}$). Other variables remained statistically flat.

| variable | orig_trend | orig_p | orig_slope | seas_trend | seas_z | seas_p | seas_slope |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `temp_c` | no trend | 0.7768 | 0.00567 | no trend | 0.697 | 0.4857 | 0.03120 |
| `precip_mm` | no trend | 0.6847 | 0.02090 | no trend | 0.181 | 0.8566 | 0.12038 |
| `pet_mm` | no trend | 0.6714 | -0.08419 | no trend | -0.542 | 0.5877 | -0.30111 |
| `water_deficit_mm` | no trend | 0.5418 | -0.11806 | no trend | -1.007 | 0.3139 | -1.86155 |
| `volumetric_soil_water_layer_1` | no trend | 0.4834 | 0.00012 | no trend | 0.387 | 0.6985 | 0.00111 |
| `ndvi` | no trend | 0.1292 | 0.00050 | increasing | 5.448 | 0.0000 | 0.00516 |

| variable | temp_c | precip_mm | pet_mm | water_deficit_mm | volumetric_soil_water_layer_1 | ndvi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `temp_c` | 1.000 | 0.622 | 0.810 | 0.264 | -0.020 | 0.906 |
| `precip_mm` | 0.622 | 1.000 | 0.222 | -0.521 | 0.522 | 0.741 |
| `pet_mm` | 0.810 | 0.222 | 1.000 | 0.717 | -0.476 | 0.611 |
| `water_deficit_mm` | 0.264 | -0.521 | 0.717 | 1.000 | -0.790 | 0.005 |
| `volumetric_soil_water_layer_1` | -0.020 | 0.522 | -0.476 | -0.790 | 1.000 | 0.209 |
| `ndvi` | 0.906 | 0.741 | 0.611 | 0.005 | 0.209 | 1.000 |
**Table 4C. Spearman Rank Correlation Matrix (2015–2024)**

| variable | temp_c | precip_mm | pet_mm | water_deficit_mm | volumetric_soil_water_layer_1 | ndvi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `temp_c` | 1.000 | 0.755 | 0.818 | 0.283 | -0.050 | 0.883 |
| `precip_mm` | 0.755 | 1.000 | 0.448 | -0.201 | 0.389 | 0.765 |
| `pet_mm` | 0.818 | 0.448 | 1.000 | 0.715 | -0.470 | 0.655 |
| `water_deficit_mm` | 0.283 | -0.201 | 0.715 | 1.000 | -0.780 | 0.080 |
| `volumetric_soil_water_layer_1` | -0.050 | 0.389 | -0.470 | -0.780 | 1.000 | 0.155 |
| `ndvi` | 0.883 | 0.765 | 0.655 | 0.080 | 0.155 | 1.000 |

**Table 5. Overall and Crop-Season OLS Regression Summary**

| Scope / Season | Pair (X vs. Y) | n | r | R² | slope | intercept | p |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Overall | `temp_c` vs. `pet_mm` | 120 | 0.810 | 0.656 | 6.45853 | 75.8727 | 0.0000 |
| Overall | `water_deficit_mm` vs. `volumetric_soil_water_layer_1` | 120 | -0.790 | 0.624 | -0.00047 | 0.2976 | 0.0000 |
| Overall | `water_deficit_mm` vs. `ndvi` | 120 | 0.005 | 0.000 | 0.00001 | 0.4271 | 0.9569 |
| Overall | `volumetric_soil_water_layer_1` vs. `ndvi` | 120 | 0.209 | 0.044 | 0.59930 | 0.2803 | 0.0219 |
| Winter Wheat | `water_deficit_mm` vs. `ndvi` | 80 | 0.722 | 0.522 | 0.00098 | 0.2283 | 0.0000 |
| Summer Maize | `water_deficit_mm` vs. `ndvi` | 30 | -0.623 | 0.388 | -0.00050 | 0.6653 | 0.0002 |
| Winter Wheat | `volumetric_soil_water_layer_1` vs. `ndvi` | 80 | -0.329 | 0.108 | -0.70775 | 0.5090 | 0.0029 |
| Summer Maize | `volumetric_soil_water_layer_1` vs. `ndvi` | 30 | 0.615 | 0.378 | 0.92461 | 0.3735 | 0.0003 |


Overall, temperature correlated strongly with NDVI ($r = 0.906$) and PET ($r = 0.810$). Water deficit correlated negatively with soil moisture ($r = -0.790$, $R^2 = 0.624$, $p < 0.0001$). Across all months, water deficit had almost zero linear link to NDVI ($r = 0.005$, $p = 0.9569$).

Season-wise regressions flipped direction. For winter wheat ($n = 80$), deficit correlated positively with NDVI ($r = 0.722$, $p < 0.0001$), while soil moisture correlated negatively with NDVI ($r = -0.329$, $p = 0.0029$). For summer maize ($n = 30$), deficit correlated negatively with NDVI ($r = -0.623$, $p = 0.0002$), while soil moisture correlated positively ($r = 0.615$, $p = 0.0003$).


![Figure 5: Pearson correlation matrix and OLS regressions](fig5_correlation_heatmap_regression.png)
*Figure 5. Pearson correlation heatmap (a) and OLS regressions for key climate, soil moisture, and NDVI pairs (b–e).*

### 3.4 Monthly Drought Grid and Spatial Contrast (2019 vs. 2021)

Severe aridity ($\text{AI} < 0.15$) appeared mostly in winter, spring, and early summer (Figure 6). Comparing 2021 against 2019 showed **+413.61 mm** (+92.56%) more rainfall. Water deficit dropped by **659.00 mm** (-39.79%). Soil moisture rose by **0.070 m³/m³** (+34.48%), and mean NDVI rose by **0.019** (+4.60%). Spatial maps confirmed broad deficit relief and widespread greening across the plain (Figure 7).


![Figure 6: Monthly water deficit grid and anomalies](fig6_monthly_drought_deficit_heatmap.png)
*Figure 6. Monthly water deficit grid (a), climatology anomalies (b), annual sums, and mean aridity index (2015–2024).*


![Figure 7: Spatial contrast of 2019 vs. 2021](fig7_spatial_deficit_ndvi_2019_2021.png)
*Figure 7. Spatial contrast of annual water deficit (~11 km) and mean NDVI (250 m) between 2019 and 2021.*

---

## 4. Discussion

## 4. Discussion

High agreement between ERA5-Land and CHIRPS ($r = 0.952$, bias $= +1.80\text{ mm}$, RMSE $= 21.39\text{ mm}$) supports using reanalysis rainfall for regional drought monitoring in Shijiazhuang (Funk et al., 2015). Still, ERA5-Land's **~11 km** grid smooths local convective storms and western mountain gradients (C3S, 2019; Farr et al., 2007).

Annual water balance confirms a persistent moisture gap. Mean annual deficit (**1,302.3 mm**) was more than double mean annual rainfall (**631.0 mm**). Dry years like 2019 (**446.87 mm**) pushed deficit up to **1,656.32 mm**, while wet years like 2021 (**860.48 mm**) cut it to **997.33 mm**.

Crop-stage stress is highly uneven. Winter wheat carried an **84.04%** deficit-to-PET ratio across 80 months. Summer maize carried only **25.43%** across 30 months. June transition months also faced high stress (**82.70%**).

The seasonal upward trend in NDVI ($Z = 5.448$, $p < 0.0001$) points to sustained greening in northern China (Didan, 2021). However, neither original nor seasonal Mann-Kendall tests found a trend in layer-1 soil moisture ($p = 0.4834$ and $0.6985$). Canopy greening therefore does not guarantee natural soil-water recovery.

Seasonal regressions also reversed direction. Across all 120 months, deficit and NDVI showed almost no linear link ($r = 0.005$, $p = 0.9569$). In winter wheat ($n = 80$), warmer spring-to-summer progression lifted both deficit and NDVI together ($r = 0.722$), while soil moisture correlated negatively with NDVI ($r = -0.329$). In summer maize ($n = 30$), higher deficit suppressed NDVI ($r = -0.623$), while higher soil moisture supported it ($r = 0.615$) (Li & Lei, 2022).

Two caveats apply. First, `FAO/GAUL/2015/level2` is deprecated, so future runs should migrate to `FAO/GAUL/2025/level2` (FAO, 2015). Second, zonal means omit farm-level irrigation, groundwater pumping, and yield records.

---

## 5. Conclusion

Over 2015–2024, Shijiazhuang experienced persistent annual water deficits (**1,302.3 mm** mean) and severe winter wheat stress (**84.04%**). Seasonal NDVI increased significantly, yet soil moisture showed no upward trend. Extreme-year contrast between 2019 and 2021 proves that wet monsoons sharply cut water deficits and lift vegetation greenness. Water managers should pair irrigation efficiency with seasonal drought alerts.

---



## References

- Copernicus Climate Change Service (C3S). (2019). *ERA5-Land monthly averaged data from 1950 to present*. ECMWF. https://cds.climate.copernicus.eu/
- Didan, K. (2021). *MODIS/Terra Vegetation Indices 16-Day L3 Global 250m SIN Grid V061 (MOD13Q1)*. NASA LP DAAC. https://lpdaac.usgs.gov/products/mod13q1v061/
- Farr, T. G., Rosen, P. A., Caro, E., Crippen, R., Duren, R., Hensley, S., Kobrick, M., Paller, M., Rodriguez, E., Roth, L., Seal, D., Shaffer, S., Shimada, J., Umland, J., Werner, M., Oskin, M., Burbank, D., & Alsdorf, D. (2007). The Shuttle Radar Topography Mission. *Reviews of Geophysics*, 45(2), RG2004. https://doi.org/10.1029/2005RG000183
- Food and Agriculture Organization of the United Nations (FAO). (2015). *Global Administrative Unit Layers (GAUL)*. https://developers.google.com/earth-engine/datasets/catalog/FAO_GAUL_2015_level2
- Funk, C., Peterson, P., Landsfeld, M., Pedreros, D., Verdin, J., Shukla, S., Husak, G., Rowland, J., Harrison, L., Hoell, A., & Michaelsen, J. (2015). The climate hazards infrared precipitation with stations—a new environmental record for monitoring extremes. *Scientific Data*, 2, 150066. https://doi.org/10.1038/sdata.2015.66
- Li, J., & Lei, H. (2022). Impacts of climate change on winter wheat and summer maize dual-cropping system in the North China Plain. *Environmental Research Communications*, 4(7), 075014. https://doi.org/10.1088/2515-7620/ac7b78
- Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., et al. (2022). *ESA WorldCover 10 m 2021 v200*. Zenodo. https://doi.org/10.5281/zenodo.7254221
