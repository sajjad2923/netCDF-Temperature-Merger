# netCDF File Merger for CMIP6/CMIP5 Temperature Datasets

This Python script merges multiple `.nc` (netCDF) files from the CMIP6 or CMIP5 temperature datasets into a single `.nc` file. The script concatenates the files along the `time` dimension and saves the resulting merged dataset as a new `.nc` file.

## Requirements

- Python 3.x
- `xarray` library (install with `pip install xarray`)
- `glob` library (pre-installed with Python)

## How to Use

1. Clone or download this repository.
2. Place all your CMIP6 or CMIP5 `.nc` temperature files into a single folder.
3. Update the `file_path` variable in the script to point to the folder where your `.nc` files are stored.
