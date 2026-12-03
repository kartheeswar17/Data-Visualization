# Automobile Market Visualization and Report

Cleans the automobile dataset (`Automobile_data.csv`), then plots how price, horsepower, engine size, fuel economy, and fuel type relate to each other. Ends with a short text report on pricing, performance, and brand positioning.

## What it does

- Loads `Automobile_data.csv` and checks shape and missing values
- Replaces `?` placeholders with missing values
- Standardizes column names to snake_case (`curb-weight` becomes `curb_weight`)
- Converts numeric columns and fills gaps with the make-wise median, then the overall median
- Removes duplicate rows
- Adds `combined_mpg` and `power_to_weight_ratio` if they aren't already present
- Plots:
  - Horsepower vs price, colored by fuel type
  - Engine size vs city MPG, colored by fuel type
  - Price distribution by body style
  - Average price by fuel type and engine type
  - Correlation heatmap of the main numeric features
  - Horsepower vs combined MPG, sized by curb weight
- Prints a market positioning report with average price, horsepower, and MPG, plus the most expensive and most affordable brands

## Setup

```
pip install pandas numpy matplotlib seaborn
```

## How to use

1. Place `Automobile_data.csv` in the working directory (or update the path in cell 1)
2. Run all cells top to bottom
3. Plots display inline and the report prints at the end

## Notes

- Nothing is saved to disk. The cleaned data lives only in memory during the run.
- Horsepower is rounded to whole numbers after imputation.
- Averages are raw means, so a few expensive cars can pull them up. Check the boxplot before trusting the brand comparison.
- The "Most Expensive" and "Most Affordable" brands are based on average price across all models of that make, which can be driven by a single model.
- The notebook was written to run after the Week 11 cleaning steps. This version includes them, so it works on the raw CSV.
