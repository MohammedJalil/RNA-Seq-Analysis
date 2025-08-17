# Quick Start Guide

Get up and running with the RNA-Seq analysis in 5 minutes!

## Prerequisites Check

Before starting, ensure you have:
- ✅ R version 4.0+ installed
- ✅ Internet connection for data download
- ✅ At least 8GB RAM available
- ✅ 10GB free disk space

## Step 1: Clone and Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/RNA-Seq-Analysis.git
cd RNA-Seq-Analysis

# Create necessary directories
mkdir -p data/GDCdata
mkdir -p data/sample_files
mkdir -p results
mkdir -p plots
```

## Step 2: Install Dependencies

Open R and run:

```r
# Install BiocManager if needed
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

# Install required packages
BiocManager::install(c("TCGAbiolinks", "DESeq2", "ggplot2", "ggrepel"))
```

## Step 3: Prepare Sample Files

Create your sample grouping files in `data/sample_files/`:

**File: `data/sample_files/group1.tsv`**
```tsv
ID.1
TCGA-SAMPLE-1
TCGA-SAMPLE-2
```

**File: `data/sample_files/group2.tsv`**
```tsv
ID.1
TCGA-SAMPLE-3
TCGA-SAMPLE-4
```

## Step 4: Configure Analysis

Edit `RNA-Seq-Analysis.R`:

```r
# Update these lines with your project details
opt$project    <- "TCGA-STAD"  # Your TCGA project
opt$grp1File  <- "data/sample_files/group1.tsv"
opt$grp2File  <- "data/sample_files/group2.tsv"
opt$wd        <- getwd()  # Current directory
```

## Step 5: Run Analysis

```r
# Source the analysis script
source("RNA-Seq-Analysis.R")
```

## Expected Timeline

- **Package Installation**: 10-30 minutes (first time only)
- **Data Download**: 15-60 minutes (depends on project size)
- **Analysis**: 5-15 minutes
- **Total First Run**: 30 minutes - 2 hours
- **Subsequent Runs**: 5-15 minutes

## Quick Troubleshooting

| Issue | Solution |
|-------|----------|
| "Package not found" | Run `BiocManager::install()` again |
| "Memory error" | Reduce `opt$maxPerGroup` to 20 |
| "Download failed" | Wait 10 minutes and retry |
| "Column names error" | Check your TSV file has `ID.1` column |

## What You'll Get

After successful completion:
- 📊 Volcano plot: `muc16Plot_volc.png`
- 🎻 Violin plot: `apcPlot_viol1.png`
- 📈 PCA plot: `pca_plot.png`
- 📋 Results in R environment
- 💾 Saved workspace: `afterDeseq_*.rimage`

## Next Steps

1. **Explore Results**: Check the generated plots
2. **Customize**: Modify parameters in the `opt` object
3. **Extend**: Add new visualizations or analyses
4. **Document**: Update README with your findings

## Need Help?

- 📖 Read the full [README.md](README.md)
- 🔍 Check [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md)
- 📝 Review [example_sample_groups.md](example_sample_groups.md)
- 🐛 Open an issue for bugs
- 💬 Ask questions in discussions

---

**Happy Analyzing! 🧬📊**
