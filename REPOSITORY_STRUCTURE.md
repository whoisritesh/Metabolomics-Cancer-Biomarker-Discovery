# Comparative Metabolomic Profiling & Biomarker Discovery in Cancer vs. Healthy Controls via MetaboAnalyst 6.0

![Platform](https://img.shields.io/badge/Platform-MetaboAnalyst%206.0-blue)
![Organism](https://img.shields.io/badge/Organism-Homo%20sapiens-orange)
![License](https://img.shields.io/badge/License-MIT-brightgreen)

This repository contains the complete, reproducible dataset, analytical scripts, high-resolution figures, and statistical outputs generated during an untargeted urine metabolomics study comparing 77 cancer patients against healthy controls using MetaboAnalyst 6.0.

---

## 📁 Repository Structure

```text
Metabolomics-Cancer-Biomarker-Discovery/
│
├── README.md                            <-- Complete repository guide & workflow documentation
├── metabolomics_cancer_biomarker_results.txt  <-- Comprehensive raw textual findings report
├── Metabolomics_Project_Summary.pdf     <-- Executive PDF report (Results, Achievements & Conclusion)
├── Rhistory.R                           <-- Reproducible R script log exported from MetaboAnalyst
│
├── data/                                <-- Complete processed & raw statistical CSV matrices
│   ├── raw_dataview.csv                 <-- Original concentration matrix (77 samples x metabolites)
│   ├── data_processed.csv               <-- Post-IQR filtering concentration matrix
│   ├── data_normalized.csv              <-- Log10 transformed & Pareto scaled dataset
│   ├── datalist.csv                     <-- Sample metadata & group assignments (Cancer vs Control)
│   ├── name_map.csv                     <-- HMDB & KEGG ID compound matching table
│   ├── fold_change.csv                  <-- Univariate fold change calculations
│   ├── t_test.csv                       <-- Student's t-test p-values & FDR values
│   ├── volcano.csv                      <-- Combined fold-change and p-value metrics
│   ├── plsda_score.csv                  <-- PLS-DA sample spatial coordinates (Components 1 & 2)
│   ├── plsda_loadings.csv               <-- PLS-DA variable loading coefficients
│   ├── plsda_vip.csv                    <-- Variable Importance in Projection (VIP) biomarker scores
│   └── pathway_results.csv              <-- Mapped KEGG pathway enrichment & topology impact metrics
│
└── figures/                             <-- High-resolution analytical & diagnostic plots
    ├── snorm_0_dpi150.png               <-- Sample concentration distribution before/after normalization
    ├── norm_0_dpi150.png                <-- Feature normalization boxplots
    ├── pls_score2d_0_dpi150.png         <-- 2D PLS-DA Score Plot showing group separation
    ├── pls_imp_0_dpi150.png             <-- Top 15 VIP biomarker feature score chart
    ├── pls_loading_0_dpi150.png         <-- PLS-DA loading plot
    ├── pls_biplot_0_dpi150.png          <-- Combined score and loading biplot
    ├── pls_pair_0_dpi96.png             <-- Component score pair matrix
    ├── volcano_0_dpi150.png             <-- Interactive Volcano Plot (View 1)
    ├── volcano_1_dpi150.png             <-- Volcano Plot with highlighted significant metabolites (View 2)
    ├── heatmap_1_dpi150.png             <-- Hierarchical Clustering Heatmap across all 77 samples
    └── path_view_0_dpi300.png           <-- KEGG Pathway Topology Impact Scatter Plot (300 DPI)
