# labour-market-analytics-outcome-measurement
An end-to-end labour market analytics project using large-scale survey data to examine employment patterns, wage determinants, gender disparities, and women's labour force participation through exploratory data analysis, OLS regression, and logistic regression.
# Labour Market Analytics & Outcome Measurement

## Project Overview

This project analyses labour market patterns using large-scale survey datasets to understand employment outcomes, wage distribution, gender disparities and women's labour force participation across India.

The analysis combines data cleaning, exploratory data analysis (EDA), statistical techniques and regression modelling to identify patterns and examine factors associated with labour market outcomes.

The project follows the **Usual Principal and Subsidiary Status (UPSS)** approach for analysing employment indicators and benchmarks selected findings against the Periodic Labour Force Survey (PLFS) 2019–20.

## Project Objectives

- Examine employment and unemployment patterns across Indian states and union territories.
- Analyse labour force participation rate (LFPR) and worker population ratio (WPR).
- Study wage distributions and gender-based earnings differences.
- Identify factors associated with women's labour force participation.
- Apply statistical models to understand the determinants of labour market outcomes.
- Compare selected analytical indicators with PLFS 2019–20.

## Dataset Overview

The project involved processing two large survey datasets:

| Dataset | Records Processed |
|---|---:|
| Labour 1 | 1.04 million+ |
| Labour 2 | 607,000+ |
| Final analytical dataset | 433,339 individuals |
| Geographic coverage | 36 States/UTs |

The datasets were cleaned, validated and prepared for statistical analysis.

*Note: The datasets are not included in this repository unless their redistribution is permitted. The analytical sample should not be interpreted as an official population estimate.*

## Methodology

### 1. Data Cleaning and Preparation
- Processed and consolidated large-scale survey records.
- Handled missing values and inconsistencies.
- Performed data validation and filtering.
- Prepared the analytical dataset for further statistical analysis.

### 2. Exploratory Data Analysis (EDA)
Examined the distribution and patterns of:
- Employment and unemployment.
- Labour Force Participation Rate (LFPR).
- Worker Population Ratio (WPR).
- Wage and earnings distribution.
- Gender-wise labour market outcomes.
- State-wise and subgroup-level variations.

### 3. Statistical Analysis

Applied descriptive and distributional analysis to understand variations across demographic and geographic groups.

### 4. Regression Modelling

**Ordinary Least Squares (OLS) Regression**
- Examined factors associated with wage outcomes.
- Analysed gender-based earnings differences.

**Logistic Regression**
- Examined factors associated with women's labour force participation.
- Evaluated the relationship between individual and socioeconomic characteristics and labour market participation.

### 5. Benchmarking

Compared selected labour market indicators with PLFS 2019–20 to provide an external reference for interpreting the analytical results.

## Key Analytical Outputs

- Processed more than 1.6 million records across two source datasets.
- Prepared a validated analytical dataset of 433,339 individuals.
- Examined labour market outcomes across 36 States/UTs.
- Analysed employment, unemployment, wages, LFPR and WPR.
- Applied OLS and Logistic Regression to investigate wage determinants and women's labour force participation.
- Conducted benchmarking against PLFS 2019–20.

## Technology Stack

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Statistical Modelling:** Statsmodels, OLS Regression, Logistic Regression
- **Data Visualisation:** Matplotlib, Seaborn (if used in the analysis)
- **Data Management:** Excel

## Suggested Repository Structure

```text
labour-market-analytics/
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_labour_market_indicators.ipynb
│   └── 04_regression_analysis.ipynb
│
├── outputs/
│   ├── charts/
│   └── tables/
│
├── README.md
└── requirements.txt
```

*Adjust the folder structure to match the files actually included in the repository.*

## Project Limitations

- The analysis is based on the available survey records and the final analytical sample.
- Results represent sample-based analytical findings and should not be interpreted as official population estimates.
- Benchmarking against PLFS 2019–20 provides a reference for comparison; differences in data definitions, coverage and methodology should be considered when interpreting results.

## Skills Demonstrated

Python | Data Cleaning | Exploratory Data Analysis | Labour Market Analytics | Statistical Analysis | OLS Regression | Logistic Regression | Gender Analysis | Data Visualisation | Socioeconomic Research

## Author

**Sakshi Urmaliya**

M.Tech – Technology and Development, IIT Bombay

Interested in Data Analytics, Statistical Modelling, Public Policy and Evidence-Based Decision Making.
