# Amazon Laptop Price Analysis using Exploratory Data Analysis (EDA)

A Python-based exploratory data analysis project using laptop listings collected from Amazon India. It examines how product specifications relate to listed prices.

## Repository structure

```text
├── data/
│   ├── Amazon_laptop_analysis_cleaned.csv
│   └── README.md
├── notebooks/
│   └── laptop_price_eda.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

The original uploaded ZIP is retained in the repository root; it contains the original HTML notebook export, PowerPoint presentation, and dataset. The separate `.xls`-named dataset is also retained. Inspection showed that this `.xls` file is actually UTF-8 comma-separated text, not an Excel workbook. A correctly named CSV copy is included in `data/`.

## Dataset

**477 records, 8 columns:** `Laptop_Name`, `Color`, `RAM`, `Weight_kg`, `OS`, `Model`, `ROM`, and `Price` (INR).

The supplied cleaned dataset has no null values. The original workflow describes Selenium-based extraction from Amazon India. The `Model` field contains mixed model/specification tokens in the sample, so interpret it cautiously. Brand is not a separate source column; brand-level analysis requires a validated extraction step.

## Analysis

The Jupyter notebook covers:
- Dataset overview, data types, missing values, and duplicate checks
- Price and feature distributions
- RAM, ROM, and weight versus price
- Correlation heatmap
- Pearson correlation hypothesis test for RAM and price
- IQR-based potential price-outlier review

## Run locally

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/laptop_price_eda.ipynb` and run cells from top to bottom.

## Limitations

- This is exploratory analysis, not a production price prediction model.
- Correlation does not establish causation.
- Amazon prices and availability change; this is a historical snapshot, not a live feed.
- Listing specifications can be incomplete or inconsistently formatted.
- Imputed values in the supplied cleaned data may affect statistical results. Review the original cleaning process before business use.
- Any future scraping must comply with Amazon's current terms, robots instructions, and applicable law.

## Author

**N. Pavan Kumar**
