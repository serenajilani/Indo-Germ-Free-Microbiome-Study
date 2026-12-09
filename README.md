# Indo-Germ-Free-Microbiome-Study
This study aimed to assess the impact of the Indo-Immigrant vs Indo-Canadian gut microbiome on susceptibility to inflammatory bowel disease. 
# 16S rRNA Amplicon & Downstream Microbiome Analysis Pipeline

Reproducible QIIME 2 (v2024.10) and R (phyloseq, vegan, ggpubr) workflow for 16S rRNA gene sequencing analysis, alpha and beta diversity testing, donor-recipient engraftment quantification, and PICRUSt2 functional pathway analysis.

## Overview

This workflow analyzes 16S rRNA amplicon data across four cohort groups:

- Indo-Immigrant Donor
- Indo-Immigrant
- Indo-Canadian Donor
- Indo-Canadian

Pipeline components covered:

1. QIIME 2 (v2024.10) amplicon processing, Greengenes taxonomic classification, phylogenetic tree construction, rarefaction (49,022 reads), and export of feature tables, taxonomic tables, and distance matrices.
2. phyloseq object construction, taxonomic cleaning, and relative abundance / group-faceted bar plots.
3. Alpha diversity analysis (Shannon diversity, Pielou's evenness, and Observed features) with Wilcoxon rank-sum tests and Kruskal-Wallis tests with Benjamini-Hochberg (BH) multiple-testing adjustment.
4. Beta diversity ordination (PCoA), global and pairwise PERMANOVA (vegan::adonis2), and homogeneity of dispersion (vegan::betadisper) for Bray-Curtis, Weighted UniFrac, and Jaccard distances.
5. Donor-recipient engraftment analysis across taxonomic levels (Species/L7, Genus/L6, Phylum/L2), including presence/absence Jaccard distance, percent shared taxa, proportional donor taxon engraftment, raincloud plots, abundance-weighted engraftment, and pooled Bray-Curtis donor-proximity permutation testing.
6. PICRUSt2 unstratified pathway abundance testing using Wilcoxon rank-sum tests with false discovery rate (FDR) correction.

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── scripts/
│   ├── qiime2_pipeline.sh                  # QIIME 2 (v2024.10) processing & export script
│   └── 16s_downstream_analysis_pipeline.R  # Consolidated R analysis & plotting script
├── metadata/                               # Sample and donor-recipient metadata TSV files
└── results/                                # Local/git-ignored QIIME 2, PICRUSt2, and R outputs
    └── r_outputs/                          # Generated CSV summaries and PNG figures
