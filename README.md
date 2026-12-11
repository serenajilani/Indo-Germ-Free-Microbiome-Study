# Indo-Germ-Free-Microbiome-Study
We investigated how the gut microbiomes of Indo-Immigrants and Indo-Canadians differ in their impact on susceptibility to inflammatory bowel disease (IBD), while evaluating microbial engraftment in a germ-free mouse fecal microbiota transplantation (FMT) model.
# 16S rRNA Amplicon & Downstream Microbiome Analysis Pipeline

Reproducible QIIME 2 (v2024.10) and R (phyloseq, vegan, ggpubr) workflow for 16S rRNA gene sequencing analysis, alpha and beta diversity testing, donor-recipient engraftment quantification, and PICRUSt2 functional pathway analysis.

## Overview

This workflow analyzes 16S rRNA amplicon data across four cohort groups:

* Indo-Immigrant Donor
* Indo-Immigrant
* Indo-Canadian Donor
* Indo-Canadian

Pipeline components covered:

1. QIIME 2 (v2024.10) amplicon processing, Greengenes taxonomic classification, phylogenetic tree construction, and export of feature tables, taxonomic tables, and distance matrices.
2. Phyloseq object construction and taxonomic cleaning (formatting resolved species names and labeling unresolved lower ranks relative to their lowest assigned rank).
3. Alpha diversity analysis (Shannon diversity index, Pielou's evenness, and Observed features) with Kruskal-Wallis tests 
4. Beta diversity ordination (PCoA with 95% confidence ellipses) and PERMANOVA (vegan::adonis2) for Jaccard dissimilarity, Weighted UniFrac, and Bray-Curtis distances.
5. Presence/absence donor-recipient engraftment analysis across taxonomic levels (Phylum/L2, Genus/L6, Species/L7), quantifying the proportion of donor taxa detected in matched recipients.
6. PICRUSt2 pathway abundance testing between recipient groups using Wilcoxon rank-sum tests 

