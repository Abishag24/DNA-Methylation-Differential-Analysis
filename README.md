# DNA Methylation Analysis: DCIS vs Adjacent-Normal Breast Tissue

Analysis of DNA methylation differences between Ductal Carcinoma In Situ (DCIS) and adjacent-normal breast tissue using Illumina HumanMethylation450K array data.

**Dataset:** [GSE66313](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66313) (55 samples: 40 DCIS, 15 normal)

---

## Overview

This repository contains my complete analysis pipeline for identifying differentially methylated CpG sites and regions in DCIS compared to adjacent-normal breast tissue. The analysis follows standard workflows from the Bioconductor minfi package and incorporates best-practice quality control steps.

## Results Summary

**Probes analyzed:** 351,166 (after quality filtering)  
**Significant DMPs:** 45,715 probes (FDR < 0.05, |logFC| > 0.2)  
- Hypermethylated in DCIS: 23,525  
- Hypomethylated in DCIS: 22,190  

**DMRs identified:** 7,705 regions

**Top differentially methylated genes:**
- SFRP2 (chr4) - hypermethylated
- RASSF1 (chr3) - hypermethylated  
- ESR1 (chr6) - hypomethylated
- CCND1 (chr11) - hypomethylated

## Key Visualizations

### Quality Control
![QC Boxplots](figures/QC_DetectionP_Boxplots.png)

*All 55 samples passed quality control (mean detection p-value < 0.05)*

### Differential Methylation
![Volcano Plot](figures/EnhancedVolcano_DMPs.png)

*Volcano plot showing 45,715 significant DMPs*

### Sample Clustering
![MDS Plot](figures/MDS_Plots.png)

*MDS plot showing separation between DCIS and normal samples*

## Methods

### Quality Control
- Detection p-value threshold < 0.05 for sample QC
- All 55 samples passed QC

### Normalization  
- Quantile normalization using `preprocessQuantile()`

### Probe Filtering
Starting probes: 485,512

Removed:
- 81,246 probes with failed detection (p > 0.01)
- 9,798 sex chromosome probes (chrX, chrY)
- 31,044 cross-reactive probes ([Chen et al. 2013](https://doi.org/10.4161/epi.23470))
- 12,258 polymorphic CpG probes (SNPs with MAF > 1%)

Final: 351,166 probes (72.3% retained)

### Statistical Analysis
- Linear modeling with empirical Bayes (limma package)
- Significance: FDR < 0.05, |logFC| > 0.2

### DMR Analysis
- Method: DMRcate (λ=1000, C=2)
- Identified 7,705 regions

### GO Enrichment
- Method: gometh (missMethyl package)
- Corrects for probe-count bias per gene

## Repository Contents
```
├── scripts/
│   └── methylation_analysis_DCIS.R    # Complete analysis pipeline
├── figures/
│   ├── QC_DetectionP_Boxplots.png     # Quality control
│   ├── MDS_Plots.png                   # Sample clustering
│   ├── EnhancedVolcano_DMPs.png       # Differential methylation
│   └── ...                             # Additional plots
├── results/
│   ├── DMPs_DCIS_vs_Normal.csv.gz              # All DMP results (compressed)
│   ├── DMPs_DCIS_vs_Normal_annotated.csv.gz    # Annotated results (compressed)
│   ├── DMRs_DCIS_vs_Normal.csv                 # DMR results
│   └── GO_enrichment_DCIS_vs_Normal.csv        # GO enrichment
└── data/
    └── README.md                       # Data download instructions
```

## How to Run

### Install Required Packages
```r
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install(c(
  "minfi",
  "IlluminaHumanMethylation450kanno.ilmn12.hg19",
  "IlluminaHumanMethylation450kmanifest",
  "missMethyl",
  "DMRcate",
  "GEOquery",
  "maxprobes"
))

install.packages(c("ggplot2", "EnhancedVolcano"))
```

### Download Data
```r
library(GEOquery)
getGEOSuppFiles("GSE66313", baseDir = "./data")
```

### Run Analysis
```r
source("scripts/methylation_analysis_DCIS.R")
```

Runtime: ~20-30 minutes

## Working with Compressed Files

Large result files are gzip-compressed. Read them directly in R:
```r
# No need to decompress first
dmps <- read.csv(gzfile("results/DMPs_DCIS_vs_Normal.csv.gz"))
dmps_annot <- read.csv(gzfile("results/DMPs_DCIS_vs_Normal_annotated.csv.gz"))
```

Or decompress in terminal:
```bash
gunzip results/*.csv.gz
```

## Software Used

- R version 4.x
- minfi 1.54.1
- limma 3.58.1
- DMRcate 3.0.0
- missMethyl 1.36.0

Full session info: `results/sessionInfo.txt`

## References

**Methods:**
- minfi: Aryee et al. (2014) Bioinformatics 30(10):1363-1369
- limma: Ritchie et al. (2015) Nucleic Acids Research 43(7):e47
- DMRcate: Peters et al. (2015) Epigenetics & Chromatin 8:6
- missMethyl: Phipson et al. (2016) Bioinformatics 32(2):286-288
- Cross-reactive probes: Chen et al. (2013) Epigenetics 8(2):203-209

**Dataset:** GSE66313 from NCBI GEO

## Notes

- Raw IDAT files not included (download from GEO)
- Large CSV files are compressed with gzip
- Analysis follows standard Bioconductor workflows

## License

MIT License - See LICENSE file

## Author

Abishag Jacquline  
Email: abishagjacquline.john@yahoo.com
