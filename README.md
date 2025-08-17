# RNA-Seq Analysis: Differential Gene Expression in TCGA-STAD MUC16 Mutation Groups

[![R](https://img.shields.io/badge/R-4.0+-blue.svg)](https://www.r-project.org/)
[![Bioconductor](https://img.shields.io/badge/Bioconductor-3.17+-green.svg)](https://bioconductor.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Complete-success.svg)](https://github.com/mohammedjalil/RNA-Seq-Analysis)
[![Bioinformatics](https://img.shields.io/badge/Bioinformatics-RNA--Seq-orange.svg)](https://github.com/mohammedjalil/RNA-Seq-Analysis)
[![Last Commit](https://img.shields.io/github/last-commit/mohammedjalil/RNA-Seq-Analysis)](https://github.com/mohammedjalil/RNA-Seq-Analysis)

## 📍 Quick Links
- [**View on GitHub**](https://github.com/mohammedjalil/RNA-Seq-Analysis) - Full repository
- [**Quick Start Guide**](QUICK_START.md) - Get running in 5 minutes
- [**Project Structure**](PROJECT_STRUCTURE.md) - Detailed organization

## Overview

This repository contains a comprehensive RNA-Seq analysis pipeline for investigating differential gene expression patterns between MUC16 mutation groups with different AJCC stages in stomach adenocarcinoma (STAD) samples from The Cancer Genome Atlas (TCGA). The project demonstrates proficiency in bioinformatics workflows, from raw data processing to biological interpretation.

## 🚀 Getting Started

**Want to run this analysis?**
1. Clone the repository
2. Install R dependencies  
3. Follow the [Quick Start Guide](QUICK_START.md)
4. Run your own RNA-Seq analysis!

*Takes about 5 minutes to set up!*

## ✨ Key Features

- **🔬 Bioinformatics Pipeline**: Complete RNA-Seq analysis from raw data to visualization
- **📊 Statistical Analysis**: DESeq2 differential expression with rigorous quality control
- **🎨 Data Visualization**: Professional plots (volcano, violin, PCA) using ggplot2
- **🔄 Reproducible**: Version-controlled packages and clear documentation
- **📚 Well-Documented**: Multiple documentation levels for different audiences
- **🚀 Production Ready**: Error handling, parameterization, and modular design

## 🎓 What You'll Learn

By exploring this repository, you'll understand:
- **RNA-Seq data processing** from raw counts to analysis
- **Quality control workflows** for genomic data
- **Statistical analysis** with proper multiple testing correction
- **Data visualization** techniques for biological data
- **Reproducible research** practices in bioinformatics

## Project Significance

Understanding the molecular mechanisms underlying cancer progression is crucial for developing targeted therapies. This analysis explores how MUC16 mutations interact with tumor staging to influence gene expression patterns, potentially revealing novel biomarkers and therapeutic targets for stomach adenocarcinoma.

## 🛠️ Technologies & Skills Demonstrated

### Programming & Analysis
- **R Programming**: Advanced statistical analysis and data manipulation
- **Bioconductor**: Specialized bioinformatics packages and workflows
- **Version Control**: Git workflow and repository management

### Bioinformatics Tools
- **TCGAbiolinks**: TCGA data access and preprocessing
- **DESeq2**: RNA-Seq differential expression analysis
- **Quality Control**: PCA, filtering, and normalization pipelines

### Data Science & Visualization
- **ggplot2**: Publication-quality scientific visualizations
- **Statistical Analysis**: Multiple testing correction, effect size estimation
- **Data Wrangling**: Large-scale genomic data processing

### Software Engineering
- **Documentation**: Multi-level user guides and technical specifications
- **Error Handling**: Comprehensive validation and troubleshooting
- **Modular Design**: Configurable parameters and extensible architecture

## Methodology

### 1. Data Acquisition and Preprocessing
- **Data Source**: TCGA-STAD (Stomach Adenocarcinoma) RNA-Seq data
- **Sample Selection**: Primary tumor samples with MUC16 mutations
- **Grouping Strategy**: 
  - Group 1: MUC16 mutations with AJCC Stage < III
  - Group 2: MUC16 mutations with AJCC Stage ≥ III

### 2. Quality Control and Filtering
- **Read Depth Filtering**: Removed loci with >90% zero counts across groups
- **Sample Quality Assessment**: Principal Component Analysis (PCA) to identify outliers
- **Normalization**: DESeq2 size factor normalization

### 3. Differential Expression Analysis
- **Statistical Framework**: DESeq2 package for RNA-Seq analysis
- **Significance Criteria**: 
  - False Discovery Rate (FDR) < 0.01
  - Absolute log2 fold change > 1.5
- **Multiple Testing Correction**: Benjamini-Hochberg procedure

### 4. Visualization and Interpretation
- **Volcano Plots**: Highlighting significant differentially expressed genes
- **Violin Plots**: Expression distribution for top genes
- **PCA Plots**: Sample clustering and outlier detection

## Software and Packages

### Core R Packages
- **TCGAbiolinks**: TCGA data access and preprocessing
- **DESeq2**: Differential expression analysis
- **ggplot2**: Data visualization
- **ggrepel**: Enhanced plot labeling

### Bioinformatics Tools
- **GDC Data Portal**: Data download and management
- **R Statistical Environment**: Primary analysis platform

## Results Summary

### Key Findings
- **Dataset**: Analyzed RNA-Seq data from TCGA-STAD samples
- **Sample Size**: Optimized group sizes for statistical power
- **Quality Control**: Implemented rigorous filtering criteria
- **Differential Expression**: Identified genes with significant expression changes between staging groups

### Biological Insights
- Genes showing differential expression between early and advanced stage MUC16-mutated tumors
- Potential biomarkers for cancer progression
- Insights into MUC16 mutation biology in stomach cancer

## 📊 Sample Results

This analysis generates:
- **Volcano plots** showing differentially expressed genes
- **PCA plots** for sample quality assessment  
- **Statistical summaries** with FDR-corrected p-values
- **Gene expression data** ready for biological interpretation

## 🎯 Portfolio Highlights

This project demonstrates my expertise in:

- **End-to-End Bioinformatics**: From raw data to biological interpretation
- **Statistical Rigor**: Proper experimental design and multiple testing correction
- **Code Quality**: Clean, documented, and maintainable R code
- **User Experience**: Multiple documentation levels and quick-start guides
- **Professional Standards**: MIT license, proper .gitignore, and version control
- **Collaboration Ready**: Clear structure for team contributions and extensions

## How to Use / Replicating the Analysis

### Prerequisites

1. **R Environment**: R version 4.0+ with Bioconductor
2. **System Requirements**: 
   - Minimum 8GB RAM
   - 10GB free disk space
   - Internet connection for data download

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/mohammedjalil/RNA-Seq-Analysis.git
   cd RNA-Seq-Analysis
   ```

2. **Install R dependencies**:
   ```r
   # Install BiocManager if not already installed
   if (!requireNamespace("BiocManager", quietly = TRUE))
       install.packages("BiocManager")
   
   # Install required packages
   BiocManager::install(c("TCGAbiolinks", "DESeq2", "ggplot2", "ggrepel"))
   ```

### Running the Analysis

1. **Set up your working directory**:
   ```r
   # Modify the working directory in RNA-Seq-Analysis.R
   opt$wd <- "path/to/your/working/directory"
   ```

2. **Configure your analysis parameters**:
   ```r
   # Update project and grouping information
   opt$project <- "TCGA-STAD"  # Your TCGA project
   opt$group1Desc <- "Your Group 1 Description"
   opt$group2Desc <- "Your Group 2 Description"
   ```

3. **Prepare your sample files**:
   - Create TSV files with sample IDs for each group
   - Ensure proper column naming (ID.1 column required)

4. **Execute the analysis**:
   ```r
   source("RNA-Seq-Analysis.R")
   ```

### Expected Outputs

- **Volcano plots**: `muc16Plot_volc.png`
- **Violin plots**: `apcPlot_viol1.png`
- **PCA plots**: `pca_plot.png`
- **Data files**: `rowRanges.csv`, R workspace files
- **Results**: Differential expression results in R environment

## File Structure

```
RNA-Seq-Analysis/
├── README.md                 # This file
├── RNA-Seq-Analysis.R       # Main analysis script
├── requirements.txt          # R package dependencies
├── .gitignore               # Git ignore patterns
├── LICENSE                  # MIT License
└── data/                    # Data directory (not tracked)
    ├── GDCdata/            # TCGA data downloads
    └── sample_files/       # Sample grouping files
```

## Troubleshooting

### Common Issues

1. **Package Installation Errors**:
   - Ensure BiocManager is properly installed
   - Check R version compatibility
   - Verify internet connection for downloads

2. **Memory Issues**:
   - Reduce `opt$maxPerGroup` value
   - Close other R sessions
   - Increase system RAM if possible

3. **Data Download Failures**:
   - Retry downloads during off-peak hours
   - Check GDC portal status
   - Verify sample IDs are correct

### Getting Help

- Check the [DESeq2 vignette](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)
- Review [TCGAbiolinks documentation](https://bioconductor.org/packages/release/bioc/vignettes/TCGAbiolinks/inst/doc/TCGAbiolinks.html)
- Open an issue in this repository for specific problems

## Contributing

This is a research project, but contributions are welcome:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Citation

If you use this analysis in your research, please cite:

- **DESeq2**: Love, M.I., Huber, W., Anders, S. (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biology, 15(12), 550.
- **TCGAbiolinks**: Colaprico, A., et al. (2016). TCGAbiolinks: an R/Bioconductor package for integrative analysis of TCGA data. Nucleic Acids Research, 44(8), e71.

## Acknowledgments

- **TCGA Research Network**: For providing the genomic data
- **Bioconductor Community**: For maintaining the analysis packages
- **University of Texas**: For computational resources and support

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact & Portfolio

- **Portfolio Website**: [mohammedjalil.com](https://mohammedjalil.com)
- **GitHub Profile**: [@mohammedjalil](https://github.com/mohammedjalil)
- **LinkedIn**: [Mohammed Jalil](https://linkedin.com/in/mohammedtaqijalil)
- **Email**: mohammed.jalil.email@gmail.com

*This project is part of my bioinformatics portfolio. Feel free to reach out for collaborations or opportunities!*

---

*Last updated: December 2024*