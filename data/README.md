# Data Download Instructions

## IDAT Files Not Included

The raw IDAT files (110 files, ~2 GB) are not included in this repository due to GitHub size limits.

## How to Download

### Option 1: Using R
```r
library(GEOquery)
getGEOSuppFiles("GSE66313", baseDir = "./data")
```

### Option 2: Manual Download

1. Visit: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66313
2. Scroll to "Supplementary file"
3. Download all `.idat.gz` files
4. Extract: `gunzip *.idat.gz`

## Expected Files

- 110 IDAT files (55 samples × 2 channels)
- Pattern: `GSM*_*_R*C*_Grn.idat` and `GSM*_*_R*C*_Red.idat`

Place all IDAT files in this `data/` directory before running the analysis script.
