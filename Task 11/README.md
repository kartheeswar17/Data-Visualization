# Automobile Data Cleaning and Analysis

Cleans the automobile dataset (`Automobile_data.csv`), fills missing numeric values, adds two engineered features, summarizes results by body style and engine location, and saves a cleaned copy.

## What it does

- Loads `Automobile_data.csv` and checks shape, columns, types, and summary stats
- Replaces `?` placeholders with proper missing values
- Reports missing values and flags columns with more than 20% missing
- Converts horsepower, peak-rpm, bore, stroke, and price to numeric
- Fills gaps using the median for each make, then the overall median as a fallback
- Creates `power_to_weight_ratio` (horsepower per 1000 units of curb weight)
- Creates `combined_mpg` (average of city and highway MPG)
- Groups averages by body style and by engine location
- Removes duplicate rows and saves `automobile_cleaned.csv`

## Setup

```
pip install pandas numpy matplotlib seaborn
```

## How to use

1. Place `Automobile_data.csv` in the working directory
2. Run all cells top to bottom
3. The cleaned file is saved as `automobile_cleaned.csv`

## Notes

- Missing values are filled with medians, not dropped, so row count is preserved until duplicates are removed.
- Horsepower is stored as a nullable integer (`Int64`) after rounding.
- The grouped tables are raw means, so compare them alongside the counts before drawing conclusions.
- The notebook imports seaborn and matplotlib but doesn't plot anything. Add plots if you need them.
- The final download step (`files.download`) only works in Google Colab. Remove it when running locally.
