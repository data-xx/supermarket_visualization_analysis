# Supermarket Sales Visualization and Analysis

An exploratory data analysis project that uses Python visualizations to examine supermarket transaction data. The analysis is presented in a Jupyter notebook and focuses on distributions, product-line activity, payment methods, and transaction values.

## Project contents

- [`supermarket_visualisation_analysis.ipynb`](supermarket_visualisation_analysis.ipynb) — the analysis notebook, including data loading, exploratory plots, and written interpretations.
- `SuperMarket Analysis.csv` — the data file expected by the notebook. It is referenced by the notebook but is not currently included in this repository; see [Data](#data) before running the notebook from a fresh clone.

## Goals

The notebook explores questions such as:

- How are unit prices and transaction amounts distributed?
- How frequently are the different product lines purchased?
- Which payment methods do customers use?
- How do transaction totals vary overall and across product lines and customer gender?

This is an exploratory visualization project, not a forecasting model or a production application.

## Tools and libraries

The notebook uses:

- Python
- Jupyter Notebook
- pandas for loading and working with tabular data
- NumPy (imported in the notebook)
- Matplotlib and Seaborn for plotting

## Data

The notebook loads its input using a relative path:

```python
sales = pd.read_csv("SuperMarket Analysis.csv")
```

Place the CSV in the same working directory as the notebook, or update the path in the data-loading cell. The notebook output describes a dataset of 1,000 transactions and 17 source columns, with no missing values reported in that run. Fields include invoice ID, branch, city, customer type, gender, product line, unit price, quantity, tax, sales, date, time, payment method, cost of goods sold, gross margin percentage, gross income, and customer rating.

The dataset is not present in the current repository snapshot, so a fresh checkout cannot run the notebook end-to-end until the CSV is supplied. Ensure you have permission to use and share any data you add; avoid committing sensitive or personally identifiable information.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/data-xx/supermarket_visualization_analysis.git
cd supermarket_visualization_analysis
```

### 2. Create and activate a Python environment (recommended)

```bash
python -m venv .venv
```

Activate it on macOS/Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install pandas numpy matplotlib seaborn notebook
```

### 4. Add the expected data file

Place `SuperMarket Analysis.csv` alongside the notebook, or change the file path in its data-loading cell.

### 5. Launch Jupyter

```bash
jupyter notebook
```

Open `supermarket_visualisation_analysis.ipynb` and run the cells from top to bottom. Running cells in order is important because later visualizations use the `sales` DataFrame and a derived `Total` column created earlier in the notebook.

## Analysis and visualizations

The notebook imports the data, inspects its structure, and explores it with a range of plots, including:

- **Histograms with KDE overlays** to compare unit-price and sales distributions.
- **A KDE plot** to show the smoothed distribution of sales values.
- **Boxplots** to inspect unit-price and basket-total spread and potential high-value outliers.
- **Countplots** to compare transaction counts by product line and payment method.
- **Violin plots** to examine transaction totals overall and by product line, with gender as a grouping variable.
- **Additional bar-plot analysis** in the later notebook cells.

The notebook also derives a `Total` field as `Unit price × Quantity` for some visualizations. The source dataset already has a `Sales` field that includes the 5% tax in the sample rows, so `Total` and `Sales` are not interchangeable. Check which measure is used in each chart before interpreting it.

## Findings recorded in the notebook

The notebook's written interpretations report that:

- Unit prices are spread relatively evenly across the approximate range of 10–100.
- Transaction values are right-skewed: most are lower or moderate, with a smaller number of large baskets creating a longer upper tail.
- Product-line transaction counts are fairly balanced. In the displayed counts, Fashion accessories has the most transactions (178) and Health and beauty the fewest (152).
- Payment counts are also fairly similar; the notebook reports e-wallet and cash as the most frequent methods and credit card as the least frequent.
- The notebook suggests that bundling or threshold-based promotions could be explored to increase basket size.

These are descriptive observations from the dataset and notebook outputs, not causal conclusions. Re-run the notebook against the intended CSV to validate counts and summaries. Transaction frequency also does not by itself indicate revenue or profitability; compare sales and gross income by category for those questions.

## Reproducibility notes

- The analysis depends on the CSV filename and working-directory path noted above.
- The notebook does not currently declare pinned dependency versions. The commands above install the libraries it imports, but exact chart rendering may vary between library versions.
- One recorded notebook cell uses Seaborn's deprecated `shade` argument for `kdeplot`; if your installed Seaborn version warns or errors, replace `shade=True` with `fill=True`.
- The notebook uses a dark Matplotlib style, which affects plot appearance.
- Outputs stored in the notebook may be from an earlier execution. Re-run cells to refresh them after changing the data or environment.

## Possible extensions

- Add the input CSV (if licensing and privacy allow) and document its source and license.
- Add a `requirements.txt` or environment file with tested dependency versions.
- Standardize date/time fields and validate derived financial measures.
- Compare sales, gross income, and average basket size by branch, city, product line, customer type, and payment method.
- Add clearer plot titles, axis labels, currency units, and a concise executive summary of verified results.

## License and attribution

No license is currently specified in the repository. Unless a license is added, reuse and redistribution of this project should not be assumed to be permitted. Add the appropriate license and dataset attribution if you intend to share or reuse the notebook or data.
