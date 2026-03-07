# DNA Methylation Analysis: DCIS vs Adjacent-Normal Breast Tissue

Genome-wide DNA methylation analysis comparing Ductal Carcinoma In Situ (DCIS) with adjacent-normal breast tissue using the Illumina HumanMethylation450K BeadChip array.

**Dataset:** [GSE66313](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66313)  
**Samples:** 55 (40 DCIS, 15 adjacent-normal)  
**Platform:** Illumina HumanMethylation450K (485,512 CpG sites)

---

## Results Summary

### Differential Methylation Probes (DMPs)
- **Probes analyzed:** 351,166 (after quality filtering, 72.3% retained)
- **Significant DMPs:** 45,715 probes (FDR < 0.05, |logFC| > 0.2)
  - **Hypermethylated in DCIS:** 23,525 probes (51.4%)
  - **Hypomethylated in DCIS:** 22,190 probes (48.6%)

### Differentially Methylated Regions (DMRs)
- **Total DMRs:** 7,705 regions
- **Top DMR genes:** SFRP2, RASSF1, ESR1, CCND1, EDNRB

### Gene Ontology Enrichment
**Top enriched pathways (FDR < 0.05):**
- Cell periphery and plasma membrane
- Anatomical structure development
- Cell junction and tissue development

---

## Analysis Workflow

### 1. Quality Control

**Purpose:** Ensure all samples have reliable methylation measurements

**Process:**
- Calculated detection p-values for each probe in each sample
- Detection p-value measures if probe signal is above background noise
- Removed samples with mean detection p-value > 0.05

**Result:** All 55 samples passed QC (mean detection p < 0.05)

![Quality Control](figures/QC_DetectionP_Boxplots.png)
*Boxplot showing distribution of detection p-values. All samples are well below the 0.05 threshold (red line), indicating high-quality data.*

---

### 2. Normalization

**Purpose:** Remove technical variation between arrays while preserving biological differences

**Process:**
- Applied quantile normalization to make probe intensities comparable across samples
- Normalizes both Infinium I and Infinium II probe types separately

**Result:** Technical variation reduced, biological signal preserved

![Normalization](figures/Raw_vs_Normalized.png)
*Density plots showing probe distributions before (left) and after (right) normalization. After normalization, samples have similar distributions while maintaining differences between DCIS and normal.*

---

### 3. Probe Filtering

**Purpose:** Remove unreliable and confounding probes

| Filter Step | Probes Removed | Reason | Remaining |
|-------------|----------------|--------|-----------|
| **Starting** | - | - | 485,512 |
| **Failed detection** | 81,246 | Poor signal quality (p > 0.01) | 404,266 |
| **Sex chromosomes** | 9,798 | X-inactivation confounding | 394,468 |
| **Cross-reactive** | 31,044 | Map to multiple genome locations¹ | 363,424 |
| **Polymorphic CpGs** | 12,258 | SNPs at CpG site (MAF > 1%) | **351,166** |

¹ Based on [Chen et al. 2013](https://doi.org/10.4161/epi.23470)

**Why remove these probes?**
- **Failed probes:** Cannot distinguish signal from noise
- **Sex chromosomes:** Females lack Y chromosome, confounds differential methylation
- **Cross-reactive:** Measure wrong genomic location, give false signals
- **Polymorphic CpGs:** Detect genetic variation, not epigenetic changes

---

### 4. Sample Clustering

**Purpose:** Verify that samples cluster by tissue type, not by technical factors

![MDS Plot](figures/MDS_Plots.png)
*Multidimensional scaling (MDS) plot showing separation between DCIS (orange) and adjacent-normal (green) samples based on the top 1,000 most variable probes. Clear separation indicates strong methylation differences between cancer and normal tissue.*

---

### 5. Differential Methylation Analysis

**Purpose:** Identify CpG sites with significantly different methylation between DCIS and normal

**Process:**
- Fitted linear model to M-values (log2 ratio of methylated/unmethylated intensities)
- Used empirical Bayes moderation to improve statistical power
- Applied FDR correction for multiple testing

**Significance criteria:**
- FDR-adjusted p-value < 0.05
- Absolute log fold-change > 0.2 (equivalent to ~15% methylation difference)

**Result:** 45,715 significant DMPs identified

#### Volcano Plot
![Volcano Plot - Basic](figures/VolcanoPlot_ggplot2.png)
*Each point represents one CpG probe. X-axis shows methylation difference (logFC), Y-axis shows significance (-log10 p-value). Points in the upper corners are significantly differentially methylated.*

#### Enhanced Volcano Plot with Gene Labels
![Volcano Plot - Enhanced](figures/EnhancedVolcano_DMPs.png)
*Same data with gene labels for top DMPs. Red points indicate probes passing both FDR < 0.05 and |logFC| > 0.2 thresholds.*

---

### 6. Top Differentially Methylated CpGs

![Top 4 CpGs](figures/Top4_CpG_Plots.png)
*Beta values (0-1 scale, representing % methylation) for the four most significant DMPs. Each point is one sample, grouped by tissue type. Clear separation indicates consistent methylation differences.*

---

### 7. Differentially Methylated Regions (DMRs)

**Purpose:** Identify genomic regions (multiple adjacent CpGs) with coordinated methylation changes

**Process:**
- Used DMRcate to find clusters of significant probes
- Required minimum 2 probes per region
- Smoothed p-values across genomic space (λ=1000bp, C=2 probes)

**Result:** 7,705 DMRs identified

**Top 5 DMRs:**

| Rank | Gene | Location | # CpGs | Mean Δβ | FDR | Direction |
|------|------|----------|--------|---------|-----|-----------|
| 1 | **SFRP2** | chr4:154709441-154711675 | 42 | +22% | 3.2×10⁻⁶¹ | Hypermethylated |
| 2 | **RASSF1** | chr3:50377755-50379334 | 17 | +12% | 5.0×10⁻⁵⁸ | Hypermethylated |
| 3 | **ESR1** | chr6:152128024-152130332 | 24 | -5% | 2.3×10⁻⁵⁶ | Hypomethylated |
| 4 | **CCND1** | chr11:69468337-69469820 | 11 | -16% | 7.9×10⁻⁴⁸ | Hypomethylated |
| 5 | **EDNRB** | chr13:78492306-78494462 | 33 | +3% | 1.9×10⁻⁴² | Hypermethylated |

**Biological significance:**
- **SFRP2:** Wnt pathway inhibitor - silencing promotes tumor growth
- **RASSF1:** Tumor suppressor - commonly hypermethylated in breast cancer
- **ESR1:** Estrogen receptor - loss associated with hormone resistance
- **CCND1:** Cell cycle regulator - hypomethylation may increase expression

---

### 8. Gene Ontology Enrichment

**Purpose:** Identify biological pathways affected by methylation changes

**Process:**
- Used gometh (missMethyl package) which corrects for probe-number bias
- Tested all genes with ≥1 significant DMP
- FDR correction for multiple GO terms tested

![GO Enrichment](figures/GO_BiasCorrectionPlot.png)
*Quality control plot showing relationship between number of probes per gene and significance. The flat trend indicates successful bias correction.*

**Top enriched GO terms (FDR < 1×10⁻⁷):**

| GO Term | Function | # Genes | FDR |
|---------|----------|---------|-----|
| Cell periphery | Cell surface proteins and receptors | 3,705 | 6.9×10⁻¹³ |
| Anatomical structure development | Tissue formation and differentiation | 3,849 | 9.9×10⁻¹⁰ |
| Plasma membrane | Cell boundary and signaling | 3,377 | 9.9×10⁻¹⁰ |
| Cell junction | Cell-cell adhesion (E-cadherin, tight junctions) | 1,620 | 2.5×10⁻⁰⁸ |

**Interpretation:** Methylation changes affect genes controlling cell adhesion, tissue organization, and differentiation - all hallmarks of cancer progression.

---

## Repository Contents
```
├── scripts/
│   └── methylation_analysis_DCIS.R    # Complete analysis pipeline
├── figures/
│   ├── QC_DetectionP_Boxplots.png     # Quality control
│   ├── Raw_vs_Normalized.png          # Before/after normalization
│   ├── BetaMvalue_Distributions.png   # Data distributions
│   ├── MDS_Plots.png                  # Sample clustering
│   ├── VolcanoPlot_ggplot2.png       # Basic volcano plot
│   ├── EnhancedVolcano_DMPs.png      # Enhanced volcano plot
│   ├── Top4_CpG_Plots.png            # Top DMPs
│   └── GO_BiasCorrectionPlot.png     # GO enrichment QC
├── results/
│   ├── DMPs_DCIS_vs_Normal.csv.gz              # All 351,166 probes (compressed)
│   ├── DMPs_DCIS_vs_Normal_annotated.csv.gz    # With gene annotations (compressed)
│   ├── DMRs_DCIS_vs_Normal.csv                 # 7,705 regions
│   ├── GO_enrichment_DCIS_vs_Normal.csv        # Top 50 GO terms
│   └── sessionInfo.txt                          # R session info
└── data/
    └── README.md                       # IDAT download instructions
```

---

## How to Reproduce This Analysis

### 1. Install Required Packages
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

install.packages(c("ggplot2", "EnhancedVolcano", "RColorBrewer"))
```

### 2. Download Data from GEO
```r
library(GEOquery)
getGEOSuppFiles("GSE66313", baseDir = "./data")

# Extract IDAT files
library(R.utils)
gz_files <- list.files("./data/GSE66313/", pattern = "\\.gz$", full.names = TRUE)
sapply(gz_files, gunzip)
```

### 3. Run Analysis
```r
# Update the dataDirectory path in the script to match your setup
source("scripts/methylation_analysis_DCIS.R")
```

**Expected runtime:** 20-30 minutes  
**Memory requirement:** ~8 GB RAM

---

## Working with Result Files

### Compressed CSV Files

Large files are gzip-compressed. Read directly in R without decompressing:
```r
# Read all DMP results (351,166 probes)
dmps <- read.csv(gzfile("results/DMPs_DCIS_vs_Normal.csv.gz"))

# Read annotated results (includes gene names, genomic locations)
dmps_annot <- read.csv(gzfile("results/DMPs_DCIS_vs_Normal_annotated.csv.gz"))

# Filter for significant probes
sig_dmps <- subset(dmps, adj.P.Val < 0.05 & abs(logFC) > 0.2)
nrow(sig_dmps)  # 45,715
```

### File Descriptions

**DMPs_DCIS_vs_Normal.csv.gz** - Complete differential methylation results
- `logFC`: Methylation difference (M-value scale)
- `AveExpr`: Average methylation across all samples
- `t`: Moderated t-statistic
- `P.Value`: Raw p-value
- `adj.P.Val`: FDR-adjusted p-value (use this for filtering)
- `B`: Log-odds of differential methylation

**DMRs_DCIS_vs_Normal.csv** - Differentially methylated regions
- `seqnames`, `start`, `end`: Genomic coordinates (hg19)
- `no.cpgs`: Number of CpGs in region
- `min_smoothed_fdr`: Best p-value in region
- `meandiff`: Average methylation difference across region
- `overlapping.genes`: Genes in or near region

---

## Statistical Methods

### Linear Modeling
- **Package:** limma (empirical Bayes moderation)
- **Input:** M-values (log2[Meth/Unmeth])
- **Design:** Two-group comparison (DCIS vs Normal)
- **Moderation:** Borrows information across probes for stable variance estimates

### Multiple Testing Correction
- **Method:** Benjamini-Hochberg FDR
- **Threshold:** FDR < 0.05
- **Effect size:** |logFC| > 0.2 (β difference ~15%)

### DMR Detection
- **Method:** DMRcate (Gaussian kernel smoothing)
- **Smoothing:** λ = 1000 bp bandwidth
- **Minimum probes:** C = 2 probes per region

---

## Software Versions

- R 4.x
- minfi 1.54.1
- limma 3.58.1  
- DMRcate 3.0.0
- missMethyl 1.36.0
- maxprobes (for probe filtering)

See `results/sessionInfo.txt` for complete version information.

---

## References

### Methods
1. **minfi:** Aryee MJ et al. (2014) Bioinformatics 30(10):1363-1369
2. **limma:** Ritchie ME et al. (2015) Nucleic Acids Research 43(7):e47
3. **DMRcate:** Peters TJ et al. (2015) Epigenetics & Chromatin 8:6
4. **missMethyl:** Phipson B et al. (2016) Bioinformatics 32(2):286-288
5. **Cross-reactive probes:** Chen YA et al. (2013) Epigenetics 8(2):203-209

### Dataset
- **GEO:** GSE66313
- **Original publication:** [To be added when available]

---

## License

MIT License

## Author

Abishag Jacquline  
abishagjacquline.john@yahoo.com

---

## Notes

- Analysis follows Bioconductor minfi workflows
- IDAT files not included (download from GEO)
- All figures generated using R/ggplot2
- Beta values range 0-1 (% methylation), M-values are log2 ratios
