# data/raw/

`star_classification.csv.gz` - the original dataset, gzip-compressed to fit
GitHub's normal (non-LFS) file-size comfort zone. 100,000 rows x 18 columns,
unmodified from the Kaggle download. `pandas.read_csv()` reads `.csv.gz`
files directly (no manual decompression needed). See the root `README.md`
for source URL, owner, license and download date; schema is documented in
`docs/data_dictionary.md`.
