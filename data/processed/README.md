# data/processed/

`star_classification_clean.csv.gz` - the cleaned dataset produced by
`notebooks/03_cleaning_analysis.ipynb`, gzip-compressed: 99,999 rows x 28
columns (1 row dropped, 1 column dropped, 11 columns added). `pandas.read_csv()`
reads `.csv.gz` files directly. See `docs/cleaning_log.md` for the full list
of cleaning decisions and before/after metrics.
