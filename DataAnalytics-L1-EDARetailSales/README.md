# Retail Sales Analysis

Exploratory data analysis (EDA) of 1,000 retail transactions in Python. The goal is to understand **who the customers are, what they buy, and what drives spending**, and to turn the findings into business recommendations.

## Business Question

Who are our customers, what do they buy, and which factors drive revenue, so we can decide where to focus marketing and stock?

## Dataset

- **Source:** Retail Sales dataset from Kaggle (`retail_sales_dataset.csv`)
- **Size:** 1,000 transactions
- **Main columns:** Transaction ID, Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount
- **Product categories:** Beauty, Clothing, Electronics

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook (VS Code)

## Methodology

1. **Data inspection:** shape, data types, null values, duplicates
2. **Descriptive statistics:** mean, median, standard deviation, min and max of Age, Quantity, Price per Unit and Total Amount
3. **Time series analysis:** monthly and quarterly sales trends
4. **Customer demographics:** age groups and gender breakdown
5. **Product analysis:** revenue and units sold by category
6. **Correlation analysis** of the numeric variables
7. **Segment comparison:** spending by category and gender
8. **Insight analysis:** total revenue vs average spend per age group, and category preference by gender

## Key Findings

| Area | Finding |
|---|---|
| Typical purchase | The median transaction is **135**, while the mean is **456**. Spending is strongly right-skewed, so a few large purchases raise the average. |
| Customers | Ages range from 18 to 64 (average 41). The split is balanced: **51% female, 49% male**. |
| Categories | Electronics (156,905), Clothing (155,580) and Beauty (143,515) earn similar revenue. Average spend per transaction is close (443 to 467). |
| Gender | Average spend is almost identical: 456.55 for women vs 455.43 for men. |
| Drivers of revenue | **Price per Unit** is strongly correlated with Total Amount (r = 0.85). Quantity is moderate (r = 0.37). **Age has no effect** (r = -0.06). |
| Age groups | The 46-55 and 26-35 groups bring the most revenue. The 18-25 group has the highest average spend but a lower total, because it makes fewer purchases. |
| Category preference | Both genders spread purchases evenly across categories. Beauty appeals slightly more to women. |

## Recommendations

1. **Target the 18-25 group with offers that increase purchase frequency.** They spend the most per transaction but contribute less total revenue.
2. **Reward the 46-55 and 26-35 groups with loyalty programs.** They generate the most revenue through volume.
3. **Promote higher-priced products and bundles.** Price per unit drives revenue far more than customer age or gender, and Clothing has the lowest upper range of spending.

## Repository Structure

```
EDA-on-Retail-Sales-Data/
├── Data/
│   └── retail_sales_dataset.csv
├── Images/
│   └── (saved charts)
├── Notebook/
│   └── Retail_Sales.ipynb
└── README.md
```



## How to Run

1. Clone the repository and open the folder.
2. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Open `Notebook/Retail_Sales.ipynb` and run all cells from top to bottom.

The notebook reads the data from `../Data/retail_sales_dataset.csv`.



## Limitations

- The dataset has only 1,000 transactions, 3 product categories and no customer purchase history.
- Some findings are descriptive. They should be tested (for example with A/B tests) before large investments.

## Author

**Amna Hedhili**
