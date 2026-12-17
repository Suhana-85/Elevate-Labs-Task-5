# Grocery Store Sales Analysis (Pandas)

Task 5 – Data Analysis on CSV Files (Python Developer Internship)

## What I did
Analysed one year of sales data of a grocery store (4 cities, 700 invoices) using Pandas and Matplotlib.

- Loaded the CSV with `pd.read_csv`
- Checked shape, data types, missing values (NaN) and duplicates
- Created new columns: `sales`, `month`, `weekday`
- Filtered rows and used `loc[]` / `iloc[]`
- Used `groupby()`, `sum()` and `plot()` to build 6 charts

## Files
- `Grocery_Sales_Analysis.ipynb` – notebook with code and outputs
- `grocery_sales.csv` – synthetic sample data (randomly generated, not real records)
- `charts/` – saved chart images

## Key findings
- Total sales: Rs 3,56,579 across 700 invoices; average bill about Rs 509
- Top category: Grains (35.8% of sales); top product: Basmati Rice 5kg
- Best city: Raichur; weakest: Koppal
- Busiest weekday: Sunday
- Most used payment mode: UPI

## Run
Jupyter: `pip install pandas matplotlib notebook`, then `jupyter notebook Grocery_Sales_Analysis.ipynb`
Colab: upload the notebook and `grocery_sales.csv`, then Runtime > Run all.
