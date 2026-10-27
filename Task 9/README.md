# House Price Analysis (King County)

Cleans and explores the King County house sales dataset (`kc_house_data.csv`), adds derived features, checks for outliers, and exports a cleaned file.

## What it does

- Loads house sales data and checks shape, types, nulls, and duplicates
- Converts the sale date and builds features: sale year, property age, renovation flag, and years since renovation
- Calculates price per living square foot and price per lot square foot
- Plots boxplots for price, sqft, and the per-sqft columns
- Flags outliers using the IQR method (1.5 × IQR)
- Saves the result to `cleaned_real_estate.csv`

## Setup

```
pip install pandas numpy matplotlib seaborn
```

## How to use

1. Put `kc_house_data.csv` where the notebook expects it (`/content/` in Colab, or update the path in cell 1)
2. Run all cells top to bottom
3. The cleaned file is written to `/content/cleaned_real_estate.csv`

## Derived columns

| Column | Meaning |
|---|---|
| `Sale Year` | Year from the `date` field |
| `Property Age` | Sale year minus `yr_built` |
| `Is Renovated` | 1 if `yr_renovated` > 0, else 0 |
| `Years Since Renovation` | Sale year minus `yr_renovated` (only when renovated) |
| `Price_per_Living_Sqft` | `price / sqft_living` |
| `Price_per_Lot_Sqft` | `price / sqft_lot` |

## Notes

- Outliers are reported, not removed. Decide for yourself whether to drop them before modeling.
- Invalid dates are coerced to NaT rather than crashing the run.
- Output overwrites nothing; it writes a new file.
