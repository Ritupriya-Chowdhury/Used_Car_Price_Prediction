# Used Car Price Prediction 

## Project Overview
This project studies a used car dataset in order to predict car prices. The current stage is **data observation** using Python and pandas: understanding the columns, data types, duplicates, missing values and value ranges. A machine learning model and a Streamlit app are planned next.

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

| Numeric Column | Minimum | Median | Mean | Maximum |
| :--- | ---: | ---: | ---: | ---: |
| `model_year` | 1983 | 2011 | 2009.55 | 2021 |
| `engine_capacity` | 150 | 1,500 | 1,681.61 | 4,500 |
| `kilometers_run` | 6 | 62,000 | 67,321.93 | 900,000 |
| `price` | 120,000 | 1,520,000 | 1,909,762 | 16,000,000 |

- **Price:** The mean is higher than the median and the maximum is very large, which suggests a right-skewed distribution.

## Data Quality Issues to Check
- The year in `car_name` does not always match `model_year` (e.g. "Toyota Fielder 2011" is listed as 2016).
- `Outlandar` and `Outlander` appear as separate models.
- `Land Rover` and `Range Rover` are listed as separate brands, although Range Rover is a Land Rover model line.
- `fuel_type` combines several fuels in one value (e.g. "Petrol, Octane, LPG").
- An engine capacity of 150 cc and mileages of 6 km and 900,000 km look unusual for used cars.
- "Vitara Brezza 1994" looks wrong, as that model was launched much later.

## Next Steps
- Clean the issues listed above and handle missing values.
- Perform exploratory data analysis with visualizations.
- Engineer features such as car age.
- Train and compare machine learning models.
- Build a Streamlit app for price prediction.

## Tools Used
- Python, pandas, Jupyter Notebook