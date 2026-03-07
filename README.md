# 🧬 DNA Methylation Differential Analysis: DCIS vs Adjacent-Normal

[![GitHub](https://img.shields.io/badge/GitHub-Abishag24-blue?logo=github)](https://github.com/Abishag24)
[![Platform](https://img.shields.io/badge/Platform-Illumina%20450K-orange)](https://www.illumina.com/)
[![Language](https://img.shields.io/badge/Language-R-276DC3?logo=r)](https://www.r-project.org/)
[![Dataset](https://img.shields.io/badge/Dataset-GSE66313-red)](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66313)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Comprehensive genome-wide DNA methylation analysis comparing Ductal Carcinoma In Situ (DCIS) with adjacent-normal breast tissue using Illumina HumanMethylation450K BeadChip**

---

## 📊 Dataset Overview

| Parameter | Details |
|-----------|---------|
| **GEO Accession** | [GSE66313](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66313) |
| **Platform** | Illumina HumanMethylation450K BeadChip |
| **Total Samples** | 55 (40 DCIS, 15 Adjacent-Normal) |
| **Tissue Type** | Breast tissue (female patients) |
| **Total Probes** | 485,512 CpG sites |
| **Analysis Date** | March 2025 |

---

## 🎯 Key Findings

### 📈 Differential Methylation Results

- **351,166 high-quality probes** analyzed (72.3% of array retained after QC)
- **45,715 significantly differentially methylated probes** (FDR < 0.05, |logFC| > 0.2)
  - 23,525 hypermethylated in DCIS (51.4%)
  - 22,190 hypomethylated in DCIS (48.6%)
- **7,705 differentially methylated regions (DMRs)** identified

### 🧬 Top Differentially Methylated Genes

| Gene | Location | Direction | Significance | Function |
|------|----------|-----------|--------------|----------|
| **SFRP2** | chr4:154709441-154711675 | Hypermethylated | FDR < 1e-60 | Wnt signaling inhibitor |
| **RASSF1** | chr3:50377755-50379334 | Hypermethylated | FDR < 1e-57 | Tumor suppressor |
| **ESR1** | chr6:152128024-152130332 | Hypomethylated | FDR < 1e-56 | Estrogen receptor alpha |
| **CCND1** | chr11:69468337-69469820 | Hypomethylated | FDR < 1e-47 | Cell cycle regulator |
| **EDNRB** | chr13:78492306-78494462 | Hypomethylated | FDR < 1e-42 | Endothelin receptor B |

### 🔬 Gene Ontology Enrichment

Top enriched biological processes (FDR < 0.05):
- Cell periphery / Plasma membrane
- Anatomical structure development  
- Cell junction
- Tissue development
- Nervous system development
- System development
- Multicellular organism development

---

## 🎨 Visualizations

<table>
  <tr>
    <td align="center"><b>Quality Control</b><br/><img src="figures/QC_DetectionP_Boxplots.png" width="400"/></td>
    <td align="center"><b>Sample Clustering (MDS)</b><br/><img src="figures/MDS_Plots.png" width="400"/></td>
  </tr>
  <tr>
    <td align="center"><b>Volcano Plot</b><br/><img src="figures/EnhancedVolcano_DMPs.png" width="400"/></td>
    <td align="center"><b>Top DMPs</b><br/><img src="figures/Top4_CpG_Plots.png" width="400"/></td>
  </tr>
</table>

<details>
<summary><b>📸 View All Figures</b></summary>

- [Raw vs Normalized Density Plots](figures/Raw_vs_Normalized.png)
- [Beta and M-value Distributions](figures/BetaMvalue_Distributions.png)
- [QC Detection P-value Boxplots](figures/QC_DetectionP_Boxplots.png)
- [MDS Plots](figures/MDS_Plots.png)
- [Top 4 CpG Methylation Plots](figures/Top4_CpG_Plots.png)
- [Basic Volcano Plot](figures/VolcanoPlot_ggplot2.png)
- [Enhanced Volcano Plot](figures/EnhancedVolcano_DMPs.png)
- [GO Enrichment Bias Correction](figures/GO_BiasCorrectionPlot.png)

</details>

---

## 🔬 Analysis Pipeline
```mermaid
graph TD
    A[Raw IDAT Files<br/>110 files] --> B[Quality Control<br/>Detection P-values]
    B --> C[55 Samples PASS<br/>Mean detP < 0.05]
    C --> D[Quantile Normalization<br/>preprocessQuantile]
    D --> E[Probe Filtering]
    E --> F[Failed Probes<br/>-81,246]
    E --> G[Sex Chromosomes<br/>-9,798]
    E --> H[Cross-Reactive<br/>-31,044]
    E --> I[Polymorphic CpGs<br/>-12,258]
    F --> J[351,166 Clean Probes]
    G --> J
    H --> J
    I --> J
    J --> K[Differential Analysis<br/>limma + eBayes]
    K --> L[45,715 Significant DMPs]
    L --> M[DMR Identification<br/>DMRcate]
    M --> N[7,705 DMRs]
    N --> O[GO Enrichment<br/>missMethyl]
```

---

## 🚀 Quick Start

### Prerequisites

**R version:** ≥ 4.0.0

**Required R packages:**
```r
# Install Bioconductor packages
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

# Install CRAN packages
install.packages(c(
  "ggplot2",
  "EnhancedVolcano",
  "RColorBrewer"
))
```

### Download Data
```r
# Option 1: Download from GEO using R
library(GEOquery)
getGEOSuppFiles("GSE66313", baseDir = "./data")

# Option 2: Manual download
# Visit: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66313
# Download all supplementary files
```

### Run Analysis
```r
# Clone this repository
git clone https://github.com/Abishag24/DNA-Methylation-Differential-Analysis.git
cd DNA-Methylation-Differential-Analysis

# Update paths in the R script to match your directory
# Then run the complete analysis
source("scripts/methylation_analysis_DCIS.R")
```

**Expected runtime:** ~15-30 minutes (depending on system)

---

## 📁 Repository Structure
```
DNA-Methylation-Differential-Analysis/
│
├── README.md                          # This file
├── LICENSE                            # MIT License
├── .gitignore                         # Git ignore rules
│
├── scripts/
│   └── methylation_analysis_DCIS.R   # Complete analysis pipeline
│
├── data/
│   └── README.md                      # Data download instructions
│
├── figures/
│   ├── QC_DetectionP_Boxplots.png    # Quality control plots
│   ├── Raw_vs_Normalized.png         # Normalization assessment
│   ├── BetaMvalue_Distributions.png  # Beta/M-value distributions
│   ├── MDS_Plots.png                 # Sample clustering
│   ├── Top4_CpG_Plots.png           # Top DMPs visualization
│   ├── VolcanoPlot_ggplot2.png      # Basic volcano plot
│   ├── EnhancedVolcano_DMPs.png     # Enhanced volcano plot
│   └── GO_BiasCorrectionPlot.png    # GO enrichment QC
│
└── results/
    ├── DMPs_DCIS_vs_Normal.csv.gz              # All probe results (compressed)
    ├── DMPs_DCIS_vs_Normal_annotated.csv.gz    # Annotated results (compressed)
    ├── DMRs_DCIS_vs_Normal.csv                 # DMR results
    ├── GO_enrichment_DCIS_vs_Normal.csv        # GO enrichment results
    └── sessionInfo.txt                          # R session information
```

---

## 📦 Working with Compressed Files

Large result files are gzip-compressed to meet GitHub size limits.

### Read in R (Recommended - No Decompression Needed)
```r
# Read compressed CSV files directly
dmps <- read.csv(gzfile("results/DMPs_DCIS_vs_Normal.csv.gz"))
dmps_annot <- read.csv(gzfile("results/DMPs_DCIS_vs_Normal_annotated.csv.gz"))

# Use normally
head(dmps)
summary(dmps$adj.P.Val)
```

### Decompress in Terminal (Alternative)
```bash
gunzip results/DMPs_DCIS_vs_Normal.csv.gz
gunzip results/DMPs_DCIS_vs_Normal_annotated.csv.gz
```

### File Sizes

| File | Compressed | Decompressed | Probes |
|------|------------|--------------|--------|
| DMPs_DCIS_vs_Normal.csv | 33 MB | 95 MB | 351,166 |
| DMPs_DCIS_vs_Normal_annotated.csv | 35 MB | 99 MB | 351,166 |
| DMRs_DCIS_vs_Normal.csv | 2 MB | - | 7,705 |

---

## 🔬 Methods Summary

### Quality Control
- Detection p-value threshold: < 0.05 (sample-level)
- Probe detection threshold: p < 0.01 (probe must pass in all samples)
- All 55 samples passed QC

### Normalization
- Method: Quantile normalization (`preprocessQuantile`)
- Applied to both Type I and Type II probes

### Probe Filtering
1. **Failed probes:** Removed 81,246 probes with detection p > 0.01 in any sample
2. **Sex chromosomes:** Removed 9,798 probes on chrX and chrY
3. **Cross-reactive probes:** Removed 31,044 probes ([Chen et al. 2013](https://doi.org/10.4161/epi.23470))
4. **Polymorphic CpGs:** Removed 12,258 probes with SNPs at CpG site (MAF > 1%)

### Statistical Analysis
- **Method:** Linear modeling with empirical Bayes moderation (limma package)
- **Comparison:** DCIS vs Adjacent-Normal (paired by patient where possible)
- **Significance cutoffs:** FDR < 0.05, |logFC| > 0.2

### DMR Identification
- **Method:** DMRcate
- **Parameters:** λ = 1000, C = 2
- **Minimum probes per DMR:** 2

### Gene Ontology
- **Method:** gometh (missMethyl package)
- **Correction:** Probe-number bias correction
- **Database:** Gene Ontology Biological Processes

---

## 📊 Results Files

### DMPs_DCIS_vs_Normal.csv.gz
Complete differential methylation results for all 351,166 probes.

**Columns:**
- `logFC` - Log fold change (M-value difference)
- `AveExpr` - Average M-value across samples
- `t` - Moderated t-statistic
- `P.Value` - Raw p-value
- `adj.P.Val` - FDR-adjusted p-value
- `B` - Log-odds of differential methylation

### DMPs_DCIS_vs_Normal_annotated.csv.gz
DMP results with genomic annotations.

**Additional columns:**
- `chr`, `pos` - Genomic coordinates
- `UCSC_RefGene_Name` - Associated gene(s)
- `UCSC_RefGene_Group` - Gene region (TSS200, 5'UTR, Body, etc.)
- `Relation_to_Island` - CpG island context

### DMRs_DCIS_vs_Normal.csv
Differentially methylated regions.

**Columns:**
- `seqnames`, `start`, `end` - Genomic coordinates
- `no.cpgs` - Number of CpGs in region
- `min_smoothed_fdr` - Minimum FDR across region
- `Stouffer`, `Fisher`, `HMFDR` - Regional significance metrics
- `meandiff` - Mean methylation difference
- `overlapping.genes` - Genes overlapping region

### GO_enrichment_DCIS_vs_Normal.csv
Top 50 enriched Gene Ontology terms.

**Columns:**
- `ONTOLOGY` - BP (Biological Process), MF (Molecular Function), CC (Cellular Component)
- `TERM` - GO term description
- `N` - Number of genes in universe
- `DE` - Number of differentially methylated genes
- `P.DE` - P-value for enrichment
- `FDR` - FDR-adjusted p-value

---

## 📚 Citations

### Methods

If you use this pipeline, please cite the following tools:

- **minfi:** Aryee MJ, et al. (2014) Minfi: a flexible and comprehensive Bioconductor package for the analysis of Infinium DNA methylation microarrays. *Bioinformatics*, 30(10):1363-1369. [DOI: 10.1093/bioinformatics/btu049](https://doi.org/10.1093/bioinformatics/btu049)

- **limma:** Ritchie ME, et al. (2015) limma powers differential expression analyses for RNA-sequencing and microarray studies. *Nucleic Acids Research*, 43(7):e47. [DOI: 10.1093/nar/gkv007](https://doi.org/10.1093/nar/gkv007)

- **DMRcate:** Peters TJ, et al. (2015) De novo identification of differentially methylated regions in the human genome. *Epigenetics & Chromatin*, 8:6. [DOI: 10.1186/1756-8935-8-6](https://doi.org/10.1186/1756-8935-8-6)

- **missMethyl:** Phipson B, et al. (2016) missMethyl: an R package for analyzing data from Illumina's HumanMethylation450 platform. *Bioinformatics*, 32(2):286-288. [DOI: 10.1093/bioinformatics/btv560](https://doi.org/10.1093/bioinformatics/btv560)

- **Cross-reactive probes:** Chen YA, et al. (2013) Discovery of cross-reactive probes and polymorphic CpGs in the Illumina Infinium HumanMethylation450 microarray. *Epigenetics*, 8(2):203-209. [DOI: 10.4161/epi.23470](https://doi.org/10.4161/epi.23470)

### Dataset

Original publication for GSE66313: *[To be added when available]*

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Abishag Jacquline**

- GitHub: [@Abishag24](https://github.com/Abishag24)
- Email: abishagjacquline.john@yahoo.com

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

Feel free to check the [issues page](https://github.com/Abishag24/DNA-Methylation-Differential-Analysis/issues) if you want to contribute.

---

## ⭐ Show Your Support

Give a ⭐️ if this project helped you!

---

## 📝 Notes

- IDAT files are not included due to GitHub size limits. Download from [GEO GSE66313](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66313)
- Large CSV files are gzip-compressed
- All analysis was performed in R version 4.x
- Complete session info available in `results/sessionInfo.txt`

---

## 🔗 Related Resources

- [Illumina 450K Array Documentation](https://www.illumina.com/products/by-type/microarray-kits/infinium-methylation-epic.html)
- [minfi User's Guide](https://bioconductor.org/packages/release/bioc/vignettes/minfi/inst/doc/minfi.html)
- [DMRcate Tutorial](https://bioconductor.org/packages/release/bioc/vignettes/DMRcate/inst/doc/DMRcate.html)
- [GEO Database](https://www.ncbi.nlm.nih.gov/geo/)

---

<p align="center">
  <i>This analysis was conducted as part of advanced bioinformatics training in DNA methylation analysis</i>
</p>

<p align="center">
  Made with ❤️ and R
</p>
