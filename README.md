# DNA-Methylation-Differential-Analysis
DCIS vs Adjacent Normal Breast Tissue
This project looks at genome-wide DNA methylation differences between Ductal Carcinoma In Situ (DCIS) and adjacent normal breast tissue using Illumina 450K array data. The analysis is done entirely in R using Bioconductor packages.

**Why this question**
DCIS is an early, non-invasive form of breast cancer. Not all DCIS lesions progress to invasive cancer, which makes it a clinically tricky situation — some patients get treated aggressively for something that may never have caused harm. Understanding the epigenetic landscape of DCIS, specifically which genes are being silenced or activated through aberrant methylation, could help in identifying better biomarkers and understanding what drives early-stage progression.
This analysis asks: which CpG sites are differentially methylated between DCIS and adjacent normal tissue, where in the genome do they fall, and what biological pathways do the affected genes belong to?

**What the pipeline does**123
Raw IDAT files are loaded using minfi. Samples with poor detection p-values are removed, followed by probe-level filtering. Quantile normalization is applied via preprocessQuantile. Sex chromosome probes are excluded to avoid confounding.
Differential methylation at the probe level (DMPs) is tested using limma on M-values, with a contrast of DCIS vs Adjacent Normal. Significant probes are annotated with genomic context from the 450K annotation package. Region-level analysis (DMRs) is done using DMRcate. Finally, gene ontology enrichment is run through missMethyl, which corrects for the unequal number of probes per gene on the 450K array.

**Main findings**
The analysis identifies a set of CpGs that are significantly hypermethylated and hypomethylated in DCIS relative to normal tissue (adj.P.Val < 0.05, |logFC| > 0.2). Hypermethylation at promoter-associated CpGs is particularly notable, as this typically corresponds to transcriptional silencing of the underlying gene.
Full results are in the results/ folder. The annotated DMP table includes chromosome, position, CpG island relation, and gene region context. GO enrichment results show the top biological processes enriched among the significant CpGs.

## 🎨 Key Visualizations

### Quality Control
![QC Boxplots](figures/QC_DetectionP_Boxplots.png)

### Differential Methylation
![Volcano Plot](figures/EnhancedVolcano_DMPs.png)

### Sample Clustering
![MDS Plot](figures/MDS_Plots.png)

### Top Differentially Methylated CpGs
![Top CpGs](figures/Top4_CpG_Plots.png)
```

**How to reproduce this**
You'll need R (≥ 4.0) and the following packages:
BiocManager::install(c(
  "minfi",
  "IlluminaHumanMethylation450kanno.ilmn12.hg19",
  "IlluminaHumanMethylation450kmanifest",
  "limma",
  "DMRcate",
  "missMethyl"
))

install.packages(c("ggplot2", "RColorBrewer", "EnhancedVolcano"))
Place your IDAT files in data/raw/, update the sample sheet path at the top of analysis.R, then run:
bashRscript analysis.R
Figures go to figures/ and result tables to results/.

Repo structure
├── analysis.R
├── data/
│   └── raw/           # IDAT files (not included — too large for GitHub)
├── figures/
├── results/
└── sessionInfo.txt

**Notes**
Raw IDAT files are not included in this repo due to size. If you want to replicate with public data, GEO has several DCIS 450K datasets (e.g. GSE66313 - The one i used for my analysis).
Session info is saved in sessionInfo.txt for reproducibility.

Background
Built as part of a genomics data science portfolio project. The goal was to work through a complete methylation array workflow end-to-end — from raw IDATs to annotated DMPs and pathway analysis — using standard Bioconductor tools in a reproducible way.

[![GitHub](https://img.shields.io/badge/GitHub-Abishag24-blue?logo=github)](https://github.com/Abishag24)
[![Platform](https://img.shields.io/badge/Platform-Illumina%20450K-orange)](https://www.illumina.com/)
[![Language](https://img.shields.io/badge/Language-R-276DC3?logo=r)](https://www.r-project.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Dataset](https://img.shields.io/badge/Dataset-GSE66313-red)](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66313)

> Comprehensive 450K methylation array analysis comparing DCIS with adjacent-normal breast tissue
