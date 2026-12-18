# Results

All figures come from `data/processed/owner_occupied_forecast.csv`, `owner_occupied_forecast_by_group.csv`,
`owner_occupied_fan_base.csv` and `tenure_check_2026.csv`, written by `src/tenure_model.py`. The same numbers, with
every scenario broken down by age, are in `outputs/Owner_Occupied_Forecast.xlsx`. 2025 is actual (Census CPS/HVS
Table 12a). Scenario definitions: [methodology, section 4.4](methodology-owner-occupied-homes.md#44-scenarios).

## 1. Owner-occupied homes (millions)

| Scenario | 2025 | 2026 | 2027 | 2028 | 2029 | 2030 | 2031 | 2032 | 2033 | 2034 | 2035 | k a year 2025-31 | k a year 2025-35 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Base: mortgage from the market rate path** | 86.66 | 86.97 | 87.29 | 87.71 | 88.11 | 88.52 | 88.91 | 89.25 | 89.54 | 89.80 | 90.05 | +375 | +339 |
| Mortgage from the FOMC dots path | 86.66 | 86.97 | 87.29 | 87.71 | 88.13 | 88.55 | 88.95 | 89.30 | 89.60 | 89.88 | 90.14 | +381 | +348 |
| Mortgage 6.0% flat | 86.66 | 86.97 | 87.30 | 87.85 | 88.40 | 88.94 | 89.47 | 89.94 | 90.37 | 90.77 | 91.15 | +468 | +449 |
| Mortgage 6.5% flat | 86.66 | 86.97 | 87.29 | 87.72 | 88.14 | 88.56 | 88.95 | 89.30 | 89.60 | 89.87 | 90.12 | +382 | +346 |
| Mortgage 7.0% flat | 86.66 | 86.97 | 87.28 | 87.59 | 87.89 | 88.19 | 88.46 | 88.68 | 88.85 | 89.00 | 89.13 | +300 | +247 |
| Mortgage 7.5% flat | 86.66 | 86.97 | 87.28 | 87.47 | 87.65 | 87.83 | 87.98 | 88.08 | 88.13 | 88.15 | 88.16 | +220 | +150 |
| Mortgage 8.0% flat | 86.66 | 86.97 | 87.27 | 87.35 | 87.41 | 87.47 | 87.51 | 87.49 | 87.43 | 87.33 | 87.22 | +142 | +56 |
| Base, price/income stays at 2025 (no relief) | 86.66 | 86.97 | 87.21 | 87.42 | 87.62 | 87.81 | 87.99 | 88.11 | 88.18 | 88.23 | 88.26 | +221 | +160 |
| 8.0% flat, price/income stays at 2025 | 86.66 | 86.97 | 87.19 | 87.06 | 86.91 | 86.76 | 86.59 | 86.35 | 86.07 | 85.76 | 85.44 | -12 | -122 |
| Base, delinquency back to its 1991-2006 norm (2.2%) | 86.66 | 86.97 | 87.26 | 87.61 | 87.92 | 88.22 | 88.51 | 88.75 | 88.94 | 89.10 | 89.24 | +309 | +258 |
| Base, model estimated on 2008-2025 only | 86.66 | 86.94 | 87.17 | 87.42 | 87.66 | 87.91 | 88.12 | 88.28 | 88.40 | 88.49 | 88.57 | +244 | +191 |
| Base, 2024-25 young shortfall persists | 86.66 | 86.94 | 87.23 | 87.62 | 87.99 | 88.37 | 88.73 | 89.03 | 89.29 | 89.52 | 89.74 | +345 | +308 |
| Base, JCHS main-immigration households | 86.66 | 87.06 | 87.48 | 87.99 | 88.49 | 89.00 | 89.48 | 89.91 | 90.31 | 90.67 | 91.02 | +470 | +436 |
| Base, zero-immigration households | 86.66 | 86.77 | 86.89 | 87.10 | 87.30 | 87.49 | 87.67 | 87.79 | 87.87 | 87.91 | 87.93 | +169 | +127 |
| Base, households not calibrated to JCHS | 86.66 | 87.02 | 87.39 | 87.86 | 88.31 | 88.77 | 89.21 | 89.59 | 89.94 | 90.25 | 90.54 | +425 | +388 |
| Ownership rates by age frozen at 2025 (no model) | 86.66 | 87.38 | 88.04 | 88.66 | 89.26 | 89.86 | 90.44 | 90.96 | 91.44 | 91.88 | 92.32 | +630 | +566 |

## 2. Change on the year (thousand homes)

| Scenario | 2026 | 2027 | 2028 | 2029 | 2030 | 2031 | 2032 | 2033 | 2034 | 2035 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Base: mortgage from the market rate path** | +311 | +320 | +416 | +408 | +409 | +388 | +335 | +294 | +260 | +245 |
| Mortgage from the FOMC dots path | +311 | +320 | +418 | +416 | +422 | +402 | +348 | +308 | +274 | +260 |
| Mortgage 6.0% flat | +311 | +328 | +554 | +544 | +545 | +524 | +471 | +431 | +398 | +382 |
| Mortgage 6.5% flat | +311 | +321 | +429 | +419 | +419 | +397 | +343 | +302 | +269 | +254 |
| Mortgage 7.0% flat | +311 | +314 | +309 | +297 | +296 | +273 | +218 | +177 | +143 | +129 |
| Mortgage 7.5% flat | +311 | +307 | +192 | +179 | +177 | +152 | +97 | +56 | +22 | +8 |
| Mortgage 8.0% flat | +311 | +300 | +79 | +64 | +61 | +36 | -20 | -62 | -96 | -109 |
| Base, price/income stays at 2025 (no relief) | +311 | +240 | +208 | +197 | +197 | +174 | +119 | +78 | +44 | +30 |
| 8.0% flat, price/income stays at 2025 | +311 | +220 | -130 | -146 | -151 | -179 | -235 | -278 | -312 | -324 |
| Base, delinquency back to its 1991-2006 norm (2.2%) | +311 | +287 | +350 | +308 | +309 | +287 | +233 | +192 | +159 | +145 |
| Base, model estimated on 2008-2025 only | +276 | +236 | +251 | +241 | +242 | +218 | +161 | +119 | +87 | +74 |
| Base, 2024-25 young shortfall persists | +281 | +290 | +386 | +377 | +379 | +357 | +303 | +263 | +229 | +215 |
| Base, JCHS main-immigration households | +403 | +413 | +511 | +503 | +506 | +485 | +432 | +394 | +362 | +349 |
| Base, zero-immigration households | +109 | +117 | +210 | +200 | +199 | +177 | +122 | +77 | +39 | +21 |
| Base, households not calibrated to JCHS | +361 | +370 | +466 | +457 | +459 | +437 | +384 | +343 | +309 | +294 |
| Ownership rates by age frozen at 2025 (no model) | +719 | +660 | +617 | +605 | +602 | +577 | +519 | +478 | +447 | +433 |

## 3. National homeownership rate (%)

| Scenario | 2025 | 2026 | 2027 | 2028 | 2029 | 2030 | 2031 | 2032 | 2033 | 2034 | 2035 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Base: mortgage from the market rate path** | 65.25 | 65.03 | 64.87 | 64.82 | 64.77 | 64.72 | 64.67 | 64.61 | 64.55 | 64.49 | 64.45 |
| Mortgage from the FOMC dots path | 65.25 | 65.03 | 64.87 | 64.82 | 64.77 | 64.74 | 64.70 | 64.65 | 64.59 | 64.55 | 64.51 |
| Mortgage 6.0% flat | 65.25 | 65.03 | 64.88 | 64.93 | 64.97 | 65.03 | 65.08 | 65.11 | 65.14 | 65.18 | 65.24 |
| Mortgage 6.5% flat | 65.25 | 65.03 | 64.87 | 64.83 | 64.78 | 64.75 | 64.70 | 64.65 | 64.59 | 64.54 | 64.50 |
| Mortgage 7.0% flat | 65.25 | 65.03 | 64.87 | 64.74 | 64.60 | 64.47 | 64.34 | 64.20 | 64.05 | 63.91 | 63.79 |
| Mortgage 7.5% flat | 65.25 | 65.03 | 64.86 | 64.65 | 64.42 | 64.21 | 63.99 | 63.76 | 63.53 | 63.31 | 63.10 |
| Mortgage 8.0% flat | 65.25 | 65.03 | 64.86 | 64.56 | 64.25 | 63.95 | 63.65 | 63.34 | 63.02 | 62.72 | 62.43 |
| Base, price/income stays at 2025 (no relief) | 65.25 | 65.03 | 64.81 | 64.61 | 64.40 | 64.20 | 64.00 | 63.79 | 63.57 | 63.36 | 63.17 |
| 8.0% flat, price/income stays at 2025 | 65.25 | 65.03 | 64.80 | 64.34 | 63.88 | 63.43 | 62.98 | 62.51 | 62.04 | 61.59 | 61.15 |
| Base, delinquency back to its 1991-2006 norm (2.2%) | 65.25 | 65.03 | 64.85 | 64.75 | 64.62 | 64.50 | 64.38 | 64.25 | 64.11 | 63.98 | 63.87 |
| Base, model estimated on 2008-2025 only | 65.25 | 65.00 | 64.79 | 64.61 | 64.43 | 64.27 | 64.10 | 63.91 | 63.73 | 63.55 | 63.39 |
| Base, 2024-25 young shortfall persists | 65.25 | 65.01 | 64.83 | 64.75 | 64.68 | 64.61 | 64.54 | 64.46 | 64.37 | 64.29 | 64.23 |
| Base, JCHS main-immigration households | 65.25 | 65.02 | 64.85 | 64.79 | 64.72 | 64.67 | 64.61 | 64.55 | 64.47 | 64.41 | 64.36 |
| Base, zero-immigration households | 65.25 | 65.05 | 64.92 | 64.89 | 64.86 | 64.83 | 64.81 | 64.76 | 64.71 | 64.67 | 64.64 |
| Base, households not calibrated to JCHS | 65.25 | 65.02 | 64.85 | 64.79 | 64.72 | 64.67 | 64.61 | 64.53 | 64.46 | 64.39 | 64.34 |
| Ownership rates by age frozen at 2025 (no model) | 65.25 | 65.33 | 65.43 | 65.52 | 65.61 | 65.70 | 65.78 | 65.85 | 65.91 | 65.99 | 66.07 |

## 4. Households (millions)

| Scenario | 2025 | 2026 | 2027 | 2028 | 2029 | 2030 | 2031 | 2032 | 2033 | 2034 | 2035 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Base: mortgage from the market rate path** | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Mortgage from the FOMC dots path | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Mortgage 6.0% flat | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Mortgage 6.5% flat | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Mortgage 7.0% flat | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Mortgage 7.5% flat | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Mortgage 8.0% flat | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Base, price/income stays at 2025 (no relief) | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| 8.0% flat, price/income stays at 2025 | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Base, delinquency back to its 1991-2006 norm (2.2%) | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Base, model estimated on 2008-2025 only | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Base, 2024-25 young shortfall persists | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |
| Base, JCHS main-immigration households | 132.82 | 133.91 | 134.89 | 135.80 | 136.72 | 137.61 | 138.48 | 139.30 | 140.07 | 140.76 | 141.41 |
| Base, zero-immigration households | 132.82 | 133.38 | 133.83 | 134.22 | 134.59 | 134.95 | 135.29 | 135.57 | 135.79 | 135.94 | 136.03 |
| Base, households not calibrated to JCHS | 132.82 | 133.84 | 134.76 | 135.61 | 136.45 | 137.28 | 138.08 | 138.83 | 139.53 | 140.15 | 140.72 |
| Ownership rates by age frozen at 2025 (no model) | 132.82 | 133.74 | 134.56 | 135.31 | 136.05 | 136.78 | 137.48 | 138.13 | 138.73 | 139.25 | 139.72 |

## 5. Base case by age of householder

Ownership rate (%):

| Age group | 2025 | 2026 | 2031 | 2035 |
|---|---|---|---|---|
| <25 | 24.2 | 24.2 | 24.2 | 24.2 |
| 25-34 | 40.6 | 40.4 | 42.0 | 42.9 |
| 35-44 | 60.8 | 59.8 | 57.4 | 57.0 |
| 45-54 | 69.8 | 69.4 | 67.5 | 65.8 |
| 55-64 | 75.9 | 75.7 | 74.6 | 73.3 |
| 65-74 | 79.5 | 79.4 | 78.8 | 78.2 |
| 75+ | 77.4 | 77.5 | 77.5 | 77.3 |

Owner-occupied homes (thousand):

| Age group | 2025 | 2026 | 2031 | 2035 |
|---|---|---|---|---|
| <25 | 1,410 | 1,390 | 1,343 | 1,280 |
| 25-34 | 8,444 | 8,393 | 8,630 | 8,712 |
| 35-44 | 14,236 | 14,089 | 13,671 | 13,580 |
| 45-54 | 15,033 | 14,897 | 15,175 | 15,327 |
| 55-64 | 17,276 | 17,111 | 15,717 | 15,266 |
| 65-74 | 17,399 | 17,661 | 18,022 | 17,311 |
| 75+ | 12,862 | 13,430 | 16,353 | 18,572 |
| **Total** | 86,660 | 86,971 | 88,912 | 90,047 |

Households (thousand):

| Age group | 2025 | 2026 | 2031 | 2035 |
|---|---|---|---|---|
| <25 | 5,830 | 5,747 | 5,554 | 5,293 |
| 25-34 | 20,782 | 20,762 | 20,555 | 20,322 |
| 35-44 | 23,408 | 23,576 | 23,810 | 23,807 |
| 45-54 | 21,522 | 21,458 | 22,495 | 23,305 |
| 55-64 | 22,774 | 22,605 | 21,081 | 20,817 |
| 65-74 | 21,884 | 22,255 | 22,876 | 22,136 |
| 75+ | 16,618 | 17,337 | 21,108 | 24,038 |

**All of the net growth is in the 75+ group.** It adds 3.5m owners by 2031 as the baby boomers age,
while owners under 75 fall by 1.2m by 2031 and 2.3m by 2035. Anything that depends on home
purchases rather than the stock of owners (moves, sales, first-time buyers) grows more slowly than the headline:
75+ owners move least.

## 6. Base-case inputs

| Year | 2026 | 2027 | 2028 | 2029 | 2030 | 2031 | 2032 | 2033 | 2034 | 2035 |
|---|---|---|---|---|---|---|---|---|---|---|
| 30y mortgage rate (PMMS) % | 6.60 | 6.55 | 6.54 | 6.54 | 6.53 | 6.53 | 6.53 | 6.53 | 6.53 | 6.53 |
| Payment-to-income % | 23.82 | 22.92 | 22.89 | 22.88 | 22.87 | 22.86 | 22.87 | 22.87 | 22.87 | 22.87 |
| Delinquency % | 1.83 | 1.83 | 1.83 | 1.83 | 1.83 | 1.83 | 1.83 | 1.83 | 1.83 | 1.83 |

Price/income: 3.86 (2026), 3.73 (2027 on). The model reads last year's values, so the 2027 input moves 2028.

## 7. Uncertainty around the base case (millions)

2,000 simulations: coefficients drawn from their year-clustered covariance, plus one whole historical year's
residuals for each forecast year. Seed 7.

| Year | 10th percentile | Median | 90th percentile | Deterministic base |
|---|---|---|---|---|
| 2026 | 86.42 | 87.02 | 87.45 | 86.97 |
| 2027 | 86.59 | 87.33 | 88.02 | 87.29 |
| 2028 | 86.80 | 87.75 | 88.63 | 87.71 |
| 2029 | 87.09 | 88.15 | 89.22 | 88.11 |
| 2030 | 87.34 | 88.59 | 89.88 | 88.52 |
| 2031 | 87.54 | 88.99 | 90.41 | 88.91 |
| 2032 | 87.76 | 89.31 | 90.89 | 89.25 |
| 2033 | 87.90 | 89.63 | 91.39 | 89.54 |
| 2034 | 87.99 | 89.90 | 91.73 | 89.80 |
| 2035 | 88.04 | 90.10 | 92.15 | 90.05 |

## 8. Sensitivities at a glance (2031, millions)

| Change from the base | 2031 | vs base |
|---|---|---|
| Mortgage from the FOMC dots path | 88.95 | +0.04 |
| Mortgage 6.0% flat | 89.47 | +0.55 |
| Mortgage 6.5% flat | 88.95 | +0.04 |
| Mortgage 7.0% flat | 88.46 | -0.45 |
| Mortgage 7.5% flat | 87.98 | -0.93 |
| Mortgage 8.0% flat | 87.51 | -1.40 |
| Base, price/income stays at 2025 (no relief) | 87.99 | -0.93 |
| 8.0% flat, price/income stays at 2025 | 86.59 | -2.33 |
| Base, delinquency back to its 1991-2006 norm (2.2%) | 88.51 | -0.40 |
| Base, model estimated on 2008-2025 only | 88.12 | -0.79 |
| Base, 2024-25 young shortfall persists | 88.73 | -0.18 |
| Base, JCHS main-immigration households | 89.48 | +0.57 |
| Base, zero-immigration households | 87.67 | -1.24 |
| Base, households not calibrated to JCHS | 89.21 | +0.30 |
| Ownership rates by age frozen at 2025 (no model) | 90.44 | +1.53 |

Each 1pp on a flat mortgage rate moves 2031 by about 0.98m.

## 9. First look at 2026

Census Table 19 (quarterly ownership rates by age), first half of 2026 against the first half of 2025, beside the
model's full-year 2026 change:

| Age group | Model: 2026 minus 2025 (pp) | Census: H1-2026 minus H1-2025 (pp) | Census H1-2025 % | Census H1-2026 % |
|---|---|---|---|---|
| <35 | -0.13 | -0.50 | 36.50 | 36.00 |
| 35-44 | -1.06 | +0.35 | 60.65 | 61.00 |
| 45-54 | -0.43 | -0.45 | 69.90 | 69.45 |
| 55-64 | -0.17 | -0.15 | 75.50 | 75.35 |
| 65+ | -0.07 | -0.30 | 78.80 | 78.50 |

Census H1-2026 owner-occupied homes (FRED `EOWNOCCUSQ176N`) are 0.41m above the 2025 average; the model has +0.31m
for 2026 as a whole. The 35-44 gap is inside survey noise (about ±0.7pp per quarter) but matches the lock-in pattern
described in the methodology (section 3.4).

## 10. Comparison with JCHS

JCHS's projected owner-household growth for 2025-35 under the Census low-immigration series is +586k a year on its
average-homeownership-rate trajectory, +466k in its base scenario and +249k on its low-homeownership-rate
trajectory (JCHS, "Revised Projections Reflect Lower than Expected Immigration Levels", Figure 2:
https://www.jchs.harvard.edu/blog/revised-projections-reflect-lower-expected-immigration-levels). This model's
base case is
+339k a year over 2025-35 (+375k a year to 2031): between JCHS's most pessimistic path and its base scenario. The 90th percentile of the uncertainty band
(+549k a year over 2025-35) lies between JCHS's base scenario and its average-homeownership-rate trajectory.
