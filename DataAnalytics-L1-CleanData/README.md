# Data Cleaning: Café Sales

Cleaning a messy dataset of 10,000 café sales, without losing or inventing information.

This project is part of my Data Analytics internship at **Oasis Infobyte** (Level 1).

## Objective

- Find what is wrong in the raw data
- Fix each problem with a strategy that can be explained
- Save a clean dataset, ready for analysis

## Dataset

The raw file, `dirty_cafe_sales.csv`, has 10,000 rows and 8 columns. Each row is one sale made in 2023.

| Column | Description |
|---|---|
| `Transaction ID` | Unique code of the sale |
| `Item` | Product sold |
| `Quantity` | Number of items |
| `Price Per Unit` | Price of one item |
| `Total Spent` | Quantity × Price Per Unit |
| `Payment Method` | Cash, Credit Card or Digital Wallet |
| `Location` | In-store or Takeaway |
| `Transaction Date` | Date of the sale |

## Tools

Python, pandas, numpy, Jupyter Notebook

## Problems found

- **10,082 missing values:** 6,826 empty cells, and 3,256 cells with the words `ERROR` or `UNKNOWN`, which pandas does not count as missing
- **Wrong data types:** numbers and dates were stored as text
- **No duplicates:** 0 repeated rows and 0 repeated IDs

## How the missing values were handled

| Column | Missing | Strategy | Why |
|---|---|---|---|
| Quantity, Price Per Unit, Total Spent | 1,514 | Calculated with Quantity × Price = Total, then with the fixed price of each item | The formula was correct in all 8,544 complete rows, so the values are exact |
| Item | 969 | Filled from the price when only one item has that price. The others were labelled `Unknown` | Cake and Juice share a price, and so do Sandwich and Smoothie, so they cannot be guessed |
| Payment Method | 3,178 | Labelled `Unknown` | Using the most common value would invent thousands of payments |
| Location | 3,961 | Labelled `Unknown` | Same reason |
| Transaction Date | 460 | Kept empty | The rows are not in date order, so forward fill would be wrong |

After these steps, 26 rows still had at least two missing numbers. They were deleted (less than 0.3% of the data).

## Outliers

The IQR method found 268 high values in `Total Spent`. All of them are 25, which is 5 salads at 5.0 each. They are real sales, so they were **kept**.

## Results

| | Before | After |
|---|---|---|
| Rows | 10,000 | 9,974 |
| Missing values | 10,082 | 460 (dates only) |
| Duplicate rows | 0 | 0 |
| Correct data types | 4 of 8 | 8 of 8 |

**1,951 missing values were recovered exactly**, using the formula, the item or the price.

## Limitations

- 7,594 values are labelled `Unknown`. This includes about 32% of Payment Method and 40% of Location, so results about these two columns should be read with care.
- The 460 sales without a date must be excluded from any analysis by day or month.

## Files

- `Data/Messy/dirty_cafe_sales.csv`: raw data
- `Data/Clean/clean_cafe_sales.csv`: clean data
- `CleanData.ipynb`: notebook with every step and its explanation

## How to run

1. Install the libraries:

   ```bash
   pip install pandas numpy jupyter
   ```

2. Open the notebook in Jupyter or VS Code.
3. Check that the file paths match your computer, then run all the cells.

## Author

**Amna Hedhili** | [GitHub](https://github.com/AMNA-HEDHILI)