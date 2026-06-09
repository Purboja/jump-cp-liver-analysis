# JUMP-CP Liver Toxicity Morphological Profiling

## Overview
Morphological profiling analysis of drug-induced liver injury (DILI) using the JUMP-CP Cell Painting dataset. This analysis identifies morphological signatures of hepatotoxic compounds in Cell Painting profiles, validated against FDA DILIrank v2.0 annotations.

## Key Findings
- Batch correction reveals morphological separation between Most-DILI-Concern and No-DILI-Concern compounds in UMAP space
- Random Forest classifier achieves ROC-AUC of 0.684 vs 0.510 scrambled label control, confirming biological signal
- Nuclear features dominate predictive importance (30%), driven by DNA texture and ER-nuclear spatial relationships
- Batch correction is essential: without it, plate structure dominates UMAP and obscures biological signal

## Biological Interpretation
The most predictive features are nuclear DNA texture and ER-nuclear radial distribution features, suggesting hepatotoxic compounds preferentially alter nuclear morphology and ER-nuclear spatial organization. This is mechanistically consistent with DILI pathways involving ER stress, DNA damage response, and disruption of nuclear-cytoplasmic transport.

## Dataset
- Source: JUMP-CP (cpg0016), source_4, 26 plates
- Compounds: 17 unique compounds with DILIrank annotations
- Wells: 442 (234 Most-DILI-Concern, 208 No-DILI-Concern)
- Features: 613 morphological features (from 4,762 after feature selection)
- DILI annotations: FDA DILIrank v2.0

## Methods
1. Data: JUMP-CP Cell Painting profiles (source_4) downloaded from AWS S3
2. DILI annotations: FDA DILIrank v2.0 matched via PubChem InChIKey lookup
3. Normalization: Robust z-score (MAD) against DMSO controls per plate using pycytominer
4. Feature selection: Variance threshold, correlation threshold (r>0.9), blocklist -- 4,762 to 613 features
5. Batch correction: Plate-level z-score correction across 26 plates
6. Visualization: UMAP (cosine metric, n_neighbors=15, min_dist=0.1)
7. Classification: Random Forest with compound-level GroupKFold CV (5 folds) to prevent data leakage
8. Validation: Scrambled-label permutation negative control confirms biological signal

## Limitations and Future Work
- Only 17 compounds matched in source_4 -- expanding to all 13 sources yields ~199 annotated compounds
- Cross-source Harmony batch correction would further improve signal separation
- Validation on independent held-out compound set needed

## Author
Purboja Purkayastha, PhD
linkedin.com/in/purboja-purkayastha
