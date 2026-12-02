# Bridging the Energy Gap

A data visualization project exploring how electricity access, clean-cooking access, renewable energy consumption, and economic development changed across countries from 2000 to 2022.

The project uses World Bank World Development Indicators (WDI) data and Tableau to prepare, analyze, and visualize country-level trends. It is descriptive and observational; its findings should not be interpreted as evidence that energy access causes economic growth.

## Research questions

1. How did the overall unweighted mean and the World Bank regional means for electricity access change from 2000 to 2022?
2. Which economies had the largest observed percentage-point increase between 2000 and 2022, among those with values in both endpoint years?
3. How did unweighted country means of electricity access vary across current World Bank income groups over 2000–2022?
4. What association between electricity access and GDP per capita is observed across country-year observations from 2000 to 2022?
5. How did 2022 electricity access compare with clean cooking access and renewable energy consumption across income groups, given their different data coverage?

## Key findings

- The overall unweighted mean electricity-access rate increased from 75.5% in 2000 (211 economies with data) to 87.5% in 2022 (215). Regional means also increased; for example, South Asia rose from 51.2% to 98.3%, while Sub-Saharan Africa rose from 27.7% to 53.9%.
- Among the 211 economies with electricity-access values in both endpoint years, Timor-Leste and Afghanistan recorded the largest increases: 81.9 and 80.9 percentage points.
- In 2022, mean electricity access was 41.3% for low-income economies and 99.9% for high-income economies. These are unweighted averages by current income group.
- Electricity access and log GDP per capita had a positive pooled descriptive correlation (r = 0.74; n = 4,712). Repeated observations from the same countries and other confounding factors limit interpretation.

### 2022 energy indicators by current income group

The table reports unweighted means across economies with available values. `n` is the number of economies contributing to each mean.

| Income group | Electricity access, mean (n) | Clean cooking access, mean (n) | Renewable energy consumption, mean (n) |
|---|---:|---:|---:|
| Low income | 41.3% (25) | 13.6% (25) | 74.5% (15) |
| Lower middle income | 77.6% (47) | 41.7% (45) | 41.6% (15) |
| Upper middle income | 97.3% (58) | 82.0% (57) | 12.7% (14) |
| High income | 99.9% (85) | 99.9% (62) | 6.6% (27) |

Renewable-energy values are available for only 71 economies in 2022, compared with 189 for clean cooking and 215 for electricity access. Renewable energy consumption includes traditional biomass; its higher mean in low-income economies does not imply greater access to modern or clean household energy.

## Repository contents

| File or folder | Description |
|---|---|
| `Cleaned Output.csv` | Prepared country-year dataset used for analysis, with electricity access, clean-cooking access, renewable energy, and GDP per capita |
| `income_region_lookup.csv` | Country-code lookup for World Bank region and income-group classifications |
| `Proposed Datasets/` | Source WDI CSV exports for the four indicators |
| `Course Project Tableau Flow.tfl` | Tableau Prep flow for the data preparation workflow |
| `DataVizFinal.twb` | Tableau workbook for the project dashboards |
| `DataVizFinal_BACKUP.twb` | Backup copy of the Tableau workbook |
| `EDA.twb` | Tableau workbook for exploratory data analysis |
| `Executive Overview.png` | Screenshot of the executive overview dashboard |
| `Policy View.png` | Screenshot of the policy-focused dashboard |
| `Tableau Prep Flow.png` | Screenshot of the data preparation flow |

## Data

The source indicators are from the [World Bank World Development Indicators](https://databank.worldbank.org/source/world-development-indicators):

| Indicator | WDI code |
|---|---|
| Access to electricity (% of population) | `EG.ELC.ACCS.ZS` |
| Access to clean fuels and technologies for cooking (% of population) | `EG.CFT.ACCS.ZS` |
| Renewable energy consumption (% of total final energy consumption) | `EG.FEC.RNEW.ZS` |
| GDP per capita (constant 2015 US$) | `NY.GDP.PCAP.KD` |

The analysis covers 2000–2022 and includes 217 countries and economies. The prepared dataset contains 4,991 country-year rows. Missing indicator values are retained as missing; they are not imputed. The file has 71 missing electricity-access values, 644 missing clean-cooking values, 289 missing renewable-energy values, and 234 missing GDP-per-capita values. Coverage differs by indicator and year, so individual summaries may use different numbers of observations.

The income and region categories come from the World Bank country classification data in the lookup file. The report applies current income classifications when comparing historical observations, which is a limitation of those comparisons.

## Dashboards and data preparation

The Tableau workbooks contain exploratory analysis and the project dashboards. Open `DataVizFinal.twb` in Tableau Desktop to explore the final workbook. The screenshots below provide quick previews.

### Executive overview

![Executive overview dashboard](./Executive%20Overview.png)

### Policy view

![Policy view dashboard](./Policy%20View.png)

### Tableau Prep workflow

![Tableau Prep flow](./Tableau%20Prep%20Flow.png)

## Reproducing the analysis

1. Open `Course Project Tableau Flow.tfl` in Tableau Prep Builder and review its input and output connections before running it.
2. Open `EDA.twb` or `DataVizFinal.twb` in Tableau Desktop. The workbooks contain machine-specific data paths; use Tableau's connection settings to point to the corresponding files in this repository if needed.
3. `EDA.twb` also references `Missing Data.csv`, which is not included here. Sheets that use that source may not refresh unless you provide the file or update the workbook's connection.

Tableau Desktop and Tableau Prep Builder are required to edit or refresh the workbooks and flow.

## Limitations

- The analysis is observational and describes associations, not causal effects.
- Country-year observations are not independent; pooled correlations can reflect persistent differences between countries.
- Country-level averages are unweighted, so each country contributes equally regardless of population.
- Data availability varies across countries, indicators, and years; missing values are not imputed.
- Renewable energy consumption includes traditional biomass and is not the same measure as modern household energy access.
- Applying current income classifications to past years can obscure historical changes in country income status.
