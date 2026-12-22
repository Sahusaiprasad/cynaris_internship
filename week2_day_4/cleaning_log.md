# DATA CLEANING LOG

## Dataset
Sample employee dataset used for data cleaning practice.

## Missing Values Before Cleaning
name          1
age           1
salary        1
city          1
department    0

## Cleaning Operations
- Removed unnecessary whitespace.
- Standardized names and cities using title case.
- Standardized departments using uppercase.
- Converted invalid ages into missing values.
- Filled missing ages using mean.
- Filled missing salaries using median.
- Filled missing cities using mode.
- Replaced missing names with Unknown.
- Demonstrated forward fill separately.
- Detected outliers using IQR.
- Capped detected outliers.
- Removed duplicate rows.

## Imputation Reference Values
- Age Mean: 30.75
- Age Median: 29.00
- Salary Median: 45000.00
- City Mode: Bangalore
- Missing departments after forward fill: 0

## Invalid Ages
- Invalid ages corrected: 1

## Outlier Detection
- age: 2 outliers detected; capped to [25.12, 34.12]
- salary: 1 outliers detected; capped to [20625.00, 65625.00]

## Before and After Comparison
        Metric  Before  After
          Rows       6      6
Missing Values       4      0
Duplicate Rows       0      0

## Final Missing Values
name          0
age           0
salary        0
city          0
department    0