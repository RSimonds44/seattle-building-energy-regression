# What Drives Building Energy Use in Seattle? A Regression Analysis

**Tools:** R (`car`, `lmtest`, `sandwich`, `leaps`) · **Course:** UC Davis MSBA, BAX 441 (Fall 2026) · **Team:** Ryan Simonds and Xiang He

## Business question
Which building characteristics are associated with **site energy use intensity (EUI)**, the energy a building uses per square foot each year? The goal is to help building owners and property managers set fair energy benchmarks and decide which buildings to assess first.

## Data
- **Source:** City of Seattle, [Building Energy Benchmarking Data, 2015–Present](https://catalog.data.gov/dataset/building-energy-benchmarking-data-2015-present) (public, via Data.gov)
- Filtered to 2025 (3,610 buildings), then cleaned to **3,326 buildings** (92.1% kept)
- **Outcome:** log(Site EUI). **Predictors:** log(floor area), building age, log(number of floors), building type (65 use types grouped into 11) and neighborhood (13 areas)

## Approach
1. **Exploratory analysis:** EUI was strongly right-skewed, so it was log-transformed. Tukey's bulging rule suggested logs for floor area and floors.
2. **Model building:** compared 7 base specifications and 3 interaction models with adjusted R² and AIC, and checked the choice with stepwise (AIC) and best-subsets selection.
3. **Final model:** `log(SiteEUI) ~ log(GFA) + AgeC + log(Floors) + BuildingType + Neighborhood + BuildingType × AgeC`
4. **Diagnostics and fixes:** centered age to remove multicollinearity from the interaction (max adjusted GVIF 2.58); used HC1 robust standard errors for heteroscedasticity (Breusch-Pagan p < 0.001); Durbin-Watson showed no autocorrelation.
5. **Validation:** 70/30 train/test split. RMSE 0.529 (train) vs. 0.559 (test), so no serious overfitting.

## Key findings
- **Building type matters most.** Compared with offices of the same age, estimated EUI is about **231% higher** for food sales and service and **187% higher** for healthcare and labs. Warehouses are about 37% lower.
- **Age depends on building type.** Age has no significant effect for offices, but each extra year adds about **0.36%** EUI for education buildings and **0.15%** for multifamily.
- **Location matters.** Eight neighborhoods have significantly lower EUI than Downtown, by 13% to 21%.
- The model explains about **29% of the variation** in log(EUI). That's useful for benchmarking and spotting patterns, but not for predicting a single building's energy use.

## Recommendations
1. Set energy benchmarks **by building type** instead of one standard for all buildings.
2. Target efficiency assessments at older multifamily and education buildings, and at Downtown buildings.
3. Collect operational data (occupancy, operating hours, HVAC systems) to explain more of the variation.

## Files
| File | What it is |
|---|---|
| `analysis.Rmd` | Full R code: cleaning, model building, diagnostics, validation |
| `report/final-report.pdf` | Written report with business recommendations |
| `report/technical-appendix.pdf` | Knitted R output and charts |
| `data/building-energy-benchmark-data.csv` | Raw public dataset |

## How to run
Open `analysis.Rmd` in RStudio. The data path is relative, so it runs from this folder. Install the packages once with `install.packages(c("car", "lmtest", "sandwich", "leaps"))`, then click **Knit**.
