# Metabolic Transcriptional Programs Across Human CD8⁺ T-Cell Memory States

**An exploratory cross-dataset analysis of metabolic transcriptional patterns in human CD8⁺ T-cell memory states, with a focus on TSCM-related comparisons.**

## 1. Project Overview

This project explores metabolic transcriptional patterns associated with human CD8⁺ T-cell memory states, particularly stem cell-like memory T cells (TSCM).

The analysis examines whether selected metabolic pathways show directionally consistent enrichment patterns across two public RNA-sequencing datasets representing distinct T-cell study contexts.

The project is exploratory and focuses on interpreting existing gene set enrichment analysis (GSEA) outputs rather than establishing functional metabolic activity.

## 2. Research Question

Do metabolic pathways associated with TSCM-related cell states show similar enrichment patterns across two distinct human CD8⁺ T-cell RNA-seq datasets?

## 3. Datasets

Two publicly available datasets were considered:

- **GSE234099:** TSCM vs. TN comparison in an in-vitro differentiation context.
- **GSE147394:** TSCM vs. TCM comparison involving sorted memory T-cell subsets.

These datasets represent different study contexts and should not be interpreted as matched replication experiments.

## 4. Pathways Examined

Six MSigDB Hallmark pathways were included:

- Oxidative Phosphorylation
- Glycolysis
- Fatty Acid Metabolism
- mTORC1 Signaling
- Peroxisome
- Heme Metabolism

The analysis considered normalized enrichment scores (NES), shared leading-edge genes, and directional agreement between the comparisons.

## 5. Main Observations

Five of the six examined pathways showed positive normalized enrichment scores in both comparisons:

- Oxidative phosphorylation
- Glycolysis
- Fatty-acid metabolism
- mTORC1 signaling
- Peroxisome

Heme metabolism showed opposite enrichment directions between the two comparisons.

Directional agreement among shared leading-edge genes was also observed in the five pathways with concordant enrichment directions.

These observations are exploratory and do not establish pathway activation or metabolic function.

## 6. Evidence and Reproducibility

**Evidence status: Saved analysis outputs; not independently reproduced.**

The current report is based on previously saved GSEA results and related analysis outputs.

The complete computational pipeline, original ranked gene lists, source tables, and all analysis settings were not independently reconstructed or rerun.

The two datasets also differ in their experimental contexts. Therefore, the observed similarities should be interpreted as cross-dataset directional agreement, not independent replication.

## 7. Limitations

- The analysis is based on saved computational outputs.
- The complete analysis pipeline has not been independently reproduced.
- The datasets represent distinct experimental contexts.
- Transcript abundance does not directly measure metabolic flux or biochemical pathway activity.
- Functional validation and experimental metabolic measurements were not available.

## 8. Project Materials

The repository is being organized to document the research question, analysis outputs, figures, references, and supporting materials.

Additional files and documentation will be added as the project organization progresses.

## 9. Research Scope

This is an independent exploratory research project conducted as part of an interdisciplinary learning effort connecting electrical engineering, quantitative analysis, and computational biology.

---

**Prepared:** December 2026  
**Research area:** Computational Biology · Bioinformatics · T-cell Metabolism
