# 🇮🇳 India Population & Demographic Analysis

## Overview

This project analyses state-level data from the Census of India 2011 to compare population size, density, growth, literacy and sex ratio across states and union territories, using Python and Pandas.

## Objectives

- Find the largest and smallest states/UTs by population
- Compare population density
- Identify faster and slower decadal growth
- Compare literacy rates and sex ratios
- Compare urban and rural populations (when data is available)
- Check whether indicators are associated

## Dataset

- **Source:** Census of India 2011, Registrar General and Census Commissioner of India (https://censusindia.gov.in), and MoSPI Statistical Year Book Table 2.3 (state-wise population, decadal growth, sex ratio, density, literacy)
- **Level:** States and union territories, as of 2011 (35 units)
- **Year:** 2011
- **Data preparation:** the official table was copied into `census_2011_states.csv` using the provided template. Values were validated by checking that state populations sum to about 1.21 billion.
- **Boundary note:** Telangana, Ladakh and the Daman & Diu / Dadra & Nagar Haveli merger came after 2011, so they are not separate here.
- The data file is not included in this repository. Use the template and the official source to recreate it.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook (VS Code)

## Project Structure

```
india-demographics-analysis/
├── analysis.ipynb
├── census_2011_states_template.csv
├── README.md
├── requirements.txt
├── .gitignore
└── outputs/      (created by the notebook)
```

## How to Run

1. Clone or download this repository
2. Create and activate a virtual environment
3. `pip install -r requirements.txt`
4. Fill the template from the official Census table and save it as `census_2011_states.csv`
5. Open `analysis.ipynb` in VS Code and choose Run All

## Key Results

*(Add 3-5 findings with numbers after running the notebook.)*

## Limitations

- 2011 data only, so not current
- Boundaries changed after 2011
- State averages hide district differences
- About 35 units, so correlations are sensitive to outliers

## Future Enhancements

- District-level analysis
- Choropleth map
- 2001 vs 2011 comparison
- Update with new census data
