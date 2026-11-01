# House Price Visualization (King County)

Visual exploration of the King County house sales data. Plots how price relates to living area, grade, condition, waterfront status, location, property age, and renovation, then prints group averages.

## What it does

- Loads `kc_house_data.csv` and prints a quick overview
- Scatter plot of living area vs price, with a regression line
- Boxplots of price by grade, condition, and waterfront status
- Map-style scatter of longitude and latitude, colored by price
- Property age (sale year minus build year) vs price
- Average price for renovated vs non-renovated homes
- Average price per living square foot by grade
- Printed group averages by waterfront, grade, and condition

## Setup

```
pip install pandas matplotlib seaborn
```

## How to use

1. Place `kc_house_data.csv` in the working directory (or update the path in cell 2)
2. Run all cells top to bottom
3. Each plot displays inline; the summary averages print at the end

## Notes

- Nothing is saved to disk. Plots show inline and the notebook doesn't export a file.
- Renovation is treated as a yes/no flag based on `yr_renovated > 0`.
- Averages are raw means, so a few very expensive homes can pull them up. Check the boxplots before reading too much into the bar charts.
- The notebook doesn't clean the data first, so run the Task 9 preprocessing if you need dates or missing values handled.
