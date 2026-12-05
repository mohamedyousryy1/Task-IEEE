# House Prices - Cleaning and EDA

This is my cleaning and EDA for the Indian house prices data. The raw file has 68,192 listings and 21 columns, and most of it is messy text, so a lot of the work here is just getting it into a usable shape.

## Files

- `House_Prices_Cleaned_EDA.ipynb` - the notebook with everything in it, all 19 steps, code + outputs + charts.
- `house_prices_cleaned.csv` - the data after cleaning: 67,043 rows, 20 columns, no missing values and no duplicates.

## What I cleaned

- Dropped the columns that were no use: `Index`, `Dimensions` and `Plot Area` (both 100% empty), `Status` (only one value) and `Description` (just repeats the title).
- `Amount`: it was text like `42 Lac` or `1.60 Cr`, so I converted Lac x100,000 and Cr x10,000,000. `Call for Price` became NaN and I filled it with the median amount of the same city.
- `Price` (per sqft): threw out the impossible ones (0 or over 100,000) and filled the missing ones with the city median.
- `Carpet Area` and `Super Area`: text with mixed units (sqft, sqyrd, sqm, marla, kanal, acre...), I converted everything to sqft. Where one was missing I used the other one, then the median for the rest.
- `Floor`: split `10 out of 11` into floor number and total floors (Ground = 0).
- `Bathroom` / `Balcony`: they were text because of `> 10`, so I replaced that with 11 and converted to numbers.
- `Car Parking`: split into a count and a type (Covered / Open).
- The rest of the text columns: filled the small gaps with the most common value, and the big gaps with `Unknown`.

## What I found

- Prices are skewed to the right, so the median is the honest number here: 5,022 rupees/sqft and 6.5M rupees in total.
- Mumbai is way more expensive than everywhere else (median 20,923 per sqft, about 4x the overall median). Then New Delhi and Thane.
- Bigger flats cost more: the median amount goes from 2.7M (1 bathroom) to 9.1M (3 bathrooms) to 20M (4 bathrooms).
- Area looked like it had nothing to do with price, but that was just 12 crazy areas up to 65M sqft messing up the correlation. Without them it is 0.63.
- The things that move with price most are total amount, bathrooms and BHK.

## How to run it

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook House_Prices_Cleaned_EDA.ipynb
```
