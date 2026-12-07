# House Prices - Cleaning and EDA

This is my cleaning and EDA for the Indian house prices data. The raw file has 68,192 listings and 21 columns, and most of it is messy text, so a lot of the work here is just getting it into a usable shape.

## Files

- `TASK_IEEE.ipynb` - the notebook with the cleaning and EDA, 28 code cells and 7 charts, code + outputs.
- `house_prices_cleaned.csv.gz` - the data after cleaning: 63,726 rows, 18 columns, no missing values and no duplicates. Pandas reads it directly with `pd.read_csv('house_prices_cleaned.csv.gz')`.

## What I cleaned

- Dropped the columns that were no use: `Index`, `Dimensions` and `Plot Area` (both 100% empty), `Status` (only one value) and `Description` (just repeats the title).
- `Amount`: it was text like `42 Lac` or `1.60 Cr`, so I converted Lac x100,000 and Cr x10,000,000. `Call for Price` and anything without a number became NaN, and those rows were dropped.
- `Price` (per sqft): set the 0 and negative prices to NaN and filled the missing ones with the median of the same city (then the overall median).
- `Carpet Area` and `Super Area`: text with mixed units (sqft, sqyrd, sqm, marla, kanal, acre...), I converted everything to sqft. I also threw out areas under 100 or over 20,000 sqft as impossible. Where one was missing I used the other one, then the median for the rest.
- `Floor`: split `10 out of 11` into floor number and total floors (Ground = 0, basements = -1).
- `Bathroom` / `Balcony`: they were text because of `> 10`, so I replaced that with 11 and converted to numbers.
- `Car Parking`: split into a count and a type (Covered / Open).
- The rest of the text columns: filled the small gaps with the most common value, and the big gaps with `Unknown`.

## What I found

- Prices are skewed to the right, so the median is the honest number here: 5,060 rupees/sqft and 6.5M rupees in total.
- Mumbai is way more expensive than everywhere else (median 20,923 per sqft, about 4x the overall median). Then New Delhi (11,042) and Thane (9,854).
- Bigger flats cost more: the median amount goes from 2.55M (1 bathroom) to 9.45M (3 bathrooms) to 20.45M (4 bathrooms).
- Area barely moves with price per sqft (correlation 0.02), even after throwing out the impossible areas. It does move with the total amount though (0.70 by rank).
- The things that move with price most are total amount, bathrooms, carpet area and BHK.

## How to run it

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook TASK_IEEE.ipynb
```
