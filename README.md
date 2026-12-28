# Used Car Price Prediction 

## Project Overview
This project studies a used car dataset in order to predict car prices. **Data observation** and **data cleaning** have been done with Python and pandas. Exploratory data analysis, a machine learning model and a Streamlit app are planned next.

## Key Files
- `Used_car_price.ipynb`: notebook for loading and inspecting the data
- `car_dataset.csv`: raw dataset (1,209 rows, 10 columns)

## Data Cleaning Steps Performed
| Column | Type | Description |
| :--- | :--- | :--- |
| `car_name` | Text | Full listing name |
| `brand` | Text | Car manufacturer |
| `car_model` | Text | Model name |
| `model_year` | Integer | Model year |
| `transmission` | Text | Automatic or Manual |
| `body_type` | Text | Body style |
| `fuel_type` | Text | One or more fuel types |
| `engine_capacity` | Integer | Engine size (cc) |
| `kilometers_run` | Integer | Distance driven (km) |
| `price` | Integer | Selling price (target) |

## Data Observation Steps Performed
1. **Loading:** Read the CSV file into a pandas DataFrame.
2. **Structure:** Checked column names, data types and non-null counts (4 integer and 6 text columns).
3. **Duplicates:** Found and removed 1 duplicate row, leaving 1,208 rows.
4. **Summary Statistics:** Reviewed the numeric columns with `describe()`.
5. **Missing Values:** Checked every column for null values.
6. **Unique Values:** Inspected the categories in the text columns.

## Key Observations
- **Missing values:** Only `body_type` has them (18 rows).
- **Unique values:** 1,108 car names, 26 brands, 123 models, 2 transmission types, 7 body types and 24 fuel type combinations.
- **Body types:** Saloon is the most common (623), followed by SUV / 4x4 (203) and MPV (201).

| Numeric Column | Minimum | Median | Mean | Maximum |
| :--- | ---: | ---: | ---: | ---: |
| `model_year` | 1983 | 2011 | 2009.55 | 2021 |
| `engine_capacity` | 150 | 1,500 | 1,681.61 | 4,500 |
| `kilometers_run` | 6 | 62,000 | 67,321.93 | 900,000 |
| `price` | 120,000 | 1,520,000 | 1,909,762 | 16,000,000 |

- **Price:** The mean is higher than the median and the maximum is very large, which suggests a right-skewed distribution.

## Data Cleaning Steps Performed
1. **Duplicates:** Removed 1 duplicate row, leaving 1,208 rows.
2. **Model names:** Standardised spelling and capitalisation:
   - `Outlandar` → `Outlander`
   - `l200` → `L200`
   - `l300` → `L300`
   - `H-RV` → `HR-V`
3. **Missing body types:** Filled each empty `body_type` with the most common body type of the same `car_model`, or `Unknown` if that model has none.
4. **Brands:** Merged `Range Rover` into `Land Rover`, as Range Rover is a Land Rover model line. This leaves 25 brands.
5. **Suzuki and Maruti Suzuki:** Compared their model lists. They share no models and remain separate brands.
6. **Unclear models:** Reviewed 36 rows labelled `Other Model`, `V6`, `GLX`, `X Assista` or `Carryboy`:
   - 18 rows were given a model name by manual review of `car_name`.
   - The other 18 were labelled by brand (e.g. `Toyota Unknown`).
7. **Model year:** Corrected 65 rows where the year at the end of `car_name` did not match `model_year`, using the year from `car_name`.
8. **Vitara Brezza:** Renamed 1 Maruti Suzuki row from 1994 to `Vitara`, as the Vitara Brezza was launched much later.
9. **Listing name:** Dropped `car_name`, which was no longer needed.
10. **Fuel type:** Replaced `fuel_type` with 7 multi-hot (0/1) columns: `fuel_CNG`, `fuel_Diesel`, `fuel_Hybrid`, `fuel_LPG`, `fuel_Octane`, `fuel_Other fuel type` and `fuel_Petrol`.

**Cleaned data:** 1,208 rows and 15 columns, with no null values.

## Data Quality Issues to Check
- An engine capacity of 150 cc and mileages of 6 km and 900,000 km look unusual for used cars.
- Some `body_type` values are `Unknown`, including the renamed `Vitara` row.
- Years taken from `car_name` are assumed to be correct and should be spot-checked.
- Missing body types were filled before the unclear model names were corrected, so any that belonged to `Other Model` rows should be rechecked.

## Next Steps
- Check the remaining data quality issues and outliers.
- Save the cleaned dataset to a new CSV file.
- Perform exploratory data analysis with visualizations.
- Engineer features such as car age.
- Encode the remaining text columns.
- Train and compare machine learning models.
- Build a Streamlit app for price prediction.

## Tools Used
- Python, pandas, Jupyter Notebook
