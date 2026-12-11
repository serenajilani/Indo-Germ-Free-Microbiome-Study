# Indo-Germ-Free-Microbiome-Study
This study aimed to assess the impact of the Indo-Immigrant vs Indo-Canadian gut microbiome on susceptibility to inflammatory bowel disease. 
# 16S rRNA Amplicon & Downstream Microbiome Analysis Pipeline

Reproducible QIIME 2 (v2024.10) and R (phyloseq, vegan, ggpubr) workflow for 16S rRNA gene sequencing analysis, alpha and beta diversity testing, donor-recipient engraftment quantification, and PICRUSt2 functional pathway analysis.

## Overview

This workflow analyzes unrarefied 16S rRNA amplicon data across four cohort groups:

* Indo-Immigrant Donor
* Indo-Immigrant
* Indo-Canadian Donor
* Indo-Canadian

Pipeline components covered:

1. QIIME 2 (v2024.10) amplicon processing, Greengenes taxonomic classification, phylogenetic tree construction, and export of feature tables, taxonomic tables, and distance matrices.
2. phyloseq object construction and taxonomic cleaning (formatting resolved species names and labeling unresolved lower ranks relative to their lowest assigned rank).
3. Alpha diversity analysis (Shannon diversity index, Pielou's evenness, and Observed features) on unrarefied counts with Kruskal-Wallis tests and Benjamini-Hochberg (BH) multiple-testing adjustment.
4. Beta diversity ordination (PCoA with 95% confidence ellipses) and global and pairwise PERMANOVA (vegan::adonis2) for Jaccard dissimilarity, Weighted UniFrac, and Bray-Curtis distances.
5. Presence/absence donor-recipient engraftment analysis across taxonomic levels (Phylum/L2, Genus/L6, Species/L7), quantifying the proportion of donor taxa detected in matched recipients.
6. PICRUSt2 unstratified pathway abundance testing between recipient groups using Wilcoxon rank-sum tests with false discovery rate (FDR) correction.
   
## Repository Structure

## Repository Inputs & Outputs

Expected input files:

* metadata/sample-metadata-cleaned.tsv
* metadata/sample-metadata-donor-recipient.tsv
* results/feature-table-gg2.tsv
* results/taxonomy-exported/taxonomy.tsv
* results/tree-exported/tree.nwk
* results/jaccard-distance.DR.qza
* results/weighted-unifrac-distance.DR.qza
* results/braycurtis-distance.DR.qza
* results/feature-table-L2.tsv
* results/feature-table-L6.tsv
* results/feature-table-L7.tsv
* results/picrust2_out/pathways_out/path_abun_unstrat.tsv

Generated outputs are written to results/r_outputs/ (created automatically if not already present).
