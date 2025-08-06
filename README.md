# pandas: powerful Python data analysis toolkit

## What is it?

pandas is a Python package that provides fast, flexible, and expressive data structures designed to make working with "relational" or "labeled" data both easy and intuitive. It’s intended to be the fundamental high-level building block for performing practical, real-world data analysis in Python :contentReference[oaicite:1]{index=1}.

## Table of Contents

- Main Features  
- Where to get it  
- Dependencies  
- Installation from sources  
- License  
- Documentation  
- Background  
- Getting Help  
- Discussion and Development  
- Contributing to pandas  

## Main Features

- Easy handling of missing data (`NaN`, `NA`, `NaT`)  
- Mutable-size data containers (add or delete columns in a DataFrame)  
- Automatic and explicit data alignment via labels  
- Powerful group-by for split‑apply‑combine operations  
- Converts ragged or differently-indexed data into clean DataFrames  
- Label-based slicing, fancy indexing, subsetting  
- Intuitive merging and joining of datasets  
- Flexible reshaping, pivoting, and hierarchical axis labeling  
- Robust I/O tools: CSV, Excel, SQL, HDF5 support  
- Time-series specific functions: frequency conversion, rolling stats, shifts :contentReference[oaicite:2]{index=2}  

## Where to Get It

The source code is on GitHub at `pandas-dev/pandas`.  
To install the latest release:

```bash
# via Conda
conda install -c conda-forge pandas

# via PyPI
pip install pandas
``` :contentReference[oaicite:3]{index=3}

## Dependencies

- NumPy – essential for multidimensional arrays  
- python‑dateutil – for extended datetime parsing  
- pytz – for timezone-aware datetime handling :contentReference[oaicite:4]{index=4}  

## Installing from Source

You need `Cython` along with the dependencies above:

```bash
pip install cython
cd pandas
pip install .         # Standard install
python -m pip install -ve .  # Install in development mode
``` :contentReference[oaicite:5]{index=5}  

## License

pandas is licensed under the **BSD 3-Clause License** :contentReference[oaicite:6]{index=6}  

## Documentation

Full documentation is available via the official PyData site. Release history and changelogs are maintained on GitHub :contentReference[oaicite:7]{index=7}.

## Background & Community

Originating within AQR in 2008, pandas has evolved into one of the most widely used libraries for
