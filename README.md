# Integrated Single-Cell Transcriptomic and BCR Repertoire Analysis

An independent bioinformatics project investigating B-cell transcriptional heterogeneity, clonal expansion, receptor repertoire characteristics, and longitudinal clonotype sharing following influenza vaccination.

## Project Overview

This project integrates single-cell RNA sequencing (scRNA-seq) and paired B-cell receptor (BCR) sequencing data to investigate the relationship between transcriptionally defined B-cell states and immune repertoire characteristics.

The analytical workflow was developed in Python, encompassing quality control, dimensionality reduction, unsupervised clustering, cell-type annotation, paired BCR integration, repertoire characterisation, and statistical analysis.

### Research Objectives

- Evaluate the influence of immunoglobulin variable genes on transcriptional clustering.
- Characterise transcriptionally distinct B-cell populations.
- Integrate paired heavy- and light-chain BCR sequences with single-cell transcriptomic annotations.
- Investigate subtype-specific clonal expansion and repertoire diversity.
- Characterise V–J gene usage and CDR3 length distributions.
- Examine longitudinal clonotype sharing and the association between baseline clonal abundance and subsequent clonotype detection.

## Dataset

- **Source:** NCBI Gene Expression Omnibus (GEO)
- **Accession:** [GSE175524](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE175524)
- **Study context:** Influenza vaccination
- **Data modalities:** scRNA-seq and paired BCR sequencing
- **Analysed participant:** Donor 94
- **Timepoints:** Day 0 (D0) and Day 7 (D7)

The analysis focuses on a single participant to establish an integrated analytical workflow and explore longitudinal changes in B-cell transcriptional and repertoire characteristics.

## Analytical Workflow

| Notebook | Analysis | Key Methods |
|---|---|---|
| 01 | scRNA-seq quality control | Cell and gene filtering, mitochondrial content assessment, doublet detection |
| 02 | Transcriptional clustering | Highly variable gene selection, PCA, neighbourhood graph construction, UMAP, Leiden clustering, marker-based annotation |
| 03 | B-cell subtyping | B-cell-specific reclustering, marker gene analysis, subtype annotation |
| 04 | BCR repertoire analysis | Paired-chain integration, clonotype identification, clonal expansion, repertoire diversity, CDR3 analysis, temporal and cross-subtype repertoire overlap |

## Key Findings

### 1. Influence of immunoglobulin genes on transcriptional clustering

Immunoglobulin variable genes accounted for 8.1% of the initially selected highly variable genes.

Excluding these genes altered the principal component structure and reduced clustering fragmentation, highlighting the influence of receptor-associated transcriptional variation on unsupervised cell-state identification.

### 2. Transcriptional heterogeneity of B cells

Six transcriptionally defined B-cell populations were characterised:

- Naive B cells
- Activation-associated naive B cells
- Distinct naive-like B cells
- Conventional memory-like B cells
- FCRL5-enriched memory-like B cells
- Antibody-secreting cells

![B-cell subtype UMAP](bcell_subtype_umap.png)

*UMAP visualisation of six transcriptionally defined B-cell populations.*

![B-cell marker gene expression](bcell_marker_dotplot.png)

*Marker gene expression across refined B-cell subtypes.*

These annotations provided the transcriptional framework for subsequent BCR repertoire analysis.

### 3. Paired BCR integration and clonal expansion

A total of 15,312 cells with paired heavy- and light-chain BCR information were retained for repertoire analysis, representing 14,755 unique clonotypes.

FCRL5-enriched memory-like B cells exhibited the highest proportion of non-singleton clonotypes, followed by antibody-secreting cells.

| B-cell subtype | Non-singleton clonotypes (%) |
|---|---:|
| Naive B cells | 1.02 |
| Activation-associated naive B cells | 2.70 |
| Distinct naive-like B cells | 1.24 |
| Conventional memory-like B cells | 2.40 |
| FCRL5-enriched memory-like B cells | 14.12 |
| Antibody-secreting cells | 6.94 |

### 4. CDR3 length characteristics

Non-singleton clonotypes exhibited shorter mean heavy- and light-chain CDR3 lengths than singleton clonotypes.

Although statistically significant at the overall repertoire level, these differences were associated with negligible-to-small effect sizes.

Subtype-specific analysis identified significant differences in heavy-chain CDR3 length among activation-associated naive B cells and light-chain CDR3 length among FCRL5-enriched memory-like B cells after multiple-testing correction.

### 5. Longitudinal and cross-subtype clonotype sharing

Of the 14,755 unique clonotypes, 113 were detected at both D0 and D7.

FCRL5-enriched memory-like B cells exhibited the greatest within-subtype temporal repertoire overlap, with 101 clonotypes detected within this population at both timepoints.

Cross-subtype repertoire sharing was limited, with 62 clonotypes detected across two transcriptionally defined B-cell populations.

### 6. Baseline clonal abundance and subsequent detection

Clonotypes represented by multiple cells at D0 were more frequently detected at D7 than D0 singleton clonotypes.

| D0 expansion status | D7 detection (%) |
|---|---:|
| Singleton | 0.80 |
| Non-singleton | 17.47 |

Within FCRL5-enriched memory-like B cells, D7 detection was observed for 54.76% of baseline subtype-specific non-singleton clonotypes, compared with 9.13% of singleton clonotypes.

These findings demonstrate an association between baseline clonal abundance and subsequent detection, rather than direct evidence of biological persistence.

### Integrated Repertoire Characteristics

![Integrated repertoire characteristics](integrated_repertoire_characteristics.png)

*Integrated analysis of subtype-specific clonal expansion,
CDR3 length characteristics, temporal repertoire overlap,
and longitudinal clonotype detection.*

## Computational and Statistical Methods

- Single-cell quality control and doublet detection
- Highly variable gene selection
- Principal component analysis (PCA)
- UMAP dimensionality reduction
- Leiden clustering
- Marker-based cell-type annotation
- Paired heavy- and light-chain BCR integration
- Clonotype abundance and diversity analysis
- Sampling-depth normalisation
- V–J gene usage analysis
- CDR3 length characterisation
- Mann–Whitney U test
- Cliff's delta effect size
- Fisher's exact test
- Benjamini–Hochberg FDR correction
- Jaccard similarity and overlap coefficient

## Technologies

- Python
- JupyterLab
- Scanpy
- AnnData
- pandas
- NumPy
- SciPy
- scikit-learn
- Scrublet
- Matplotlib
- Seaborn

## Analytical Workflow

| Notebook | Analysis | Key Methods |
|---|---|---|
| [01](01_scRNA_QC.ipynb) | scRNA-seq quality control | Cell and gene filtering, mitochondrial content assessment, doublet detection |
| [02](02_scRNA_clustering.ipynb) | Transcriptional clustering | HVG selection, PCA, UMAP, Leiden clustering, marker-based annotation |
| [03](03_B_cell_characterisation.ipynb) | B-cell characterisation | B-cell-specific reclustering, marker gene analysis, subtype annotation |
| [04](04_bcr_repertoire_analysis.ipynb) | BCR repertoire analysis | Paired-chain integration, clonotype identification, clonal expansion, diversity, CDR3 analysis and longitudinal repertoire overlap |

## Reproducibility

### Computational Environment

The analysis was developed using Python 3.11 in JupyterLab
within a dedicated Conda environment.

The computational environment is documented in
`environment.yml`.

### Environment Setup

Clone the repository:

```bash
git clone https://github.com/amyurishin/single-cell-bcr-repertoire-analysis.git
cd single-cell-bcr-repertoire-analysis
```

Create and activate the Conda environment:

```bash
conda env create -f environment.yml
conda activate bcelltest
```

Launch JupyterLab from the project root directory:

```bash
jupyter lab
```

### Data Availability

The original single-cell transcriptomic and BCR sequencing
data are publicly available through NCBI GEO:

[GSE175524](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE175524)

The present analysis focuses on donor 94 at D0 and D7.

Raw sequencing data and large intermediate datasets are
not included in this repository. Users should obtain the
original datasets and configure the input and output paths
specified in each notebook.

### Execution Order

The notebooks should be executed sequentially:

1. `01_scRNA_QC.ipynb`
2. `02_scRNA_clustering.ipynb`
3. `03_B_cell_characterisation.ipynb`
4. `04_bcr_repertoire_analysis.ipynb`

Each notebook documents its analytical objectives,
methodology, parameter selection, validation checks,
results and biological interpretation.

Intermediate datasets generated in earlier notebooks
serve as inputs for subsequent analyses.

### Validation and Quality Assurance

Validation checks were incorporated throughout the
analytical workflow, including:

- Cell barcode matching between scRNA-seq and BCR data
- Verification of paired heavy- and light-chain information
- Assessment of missing or invalid receptor sequences
- Clonotype consistency checks
- Sampling-depth normalisation
- Multiple-testing correction
- Verification of exported dataset dimensions

### Reproducibility Notes

Notebook outputs are retained to facilitate inspection
of the analytical workflow and results without requiring
the complete dataset to be downloaded.

The workflow was developed and executed in a local
macOS environment. Additional dependency or path
configuration may be required on other systems.

## Limitations and Future Directions

- The analysis focuses on a single participant, limiting population-level inference.
- Unequal sampling depths may influence observed repertoire diversity, clonal abundance, and temporal overlap.
- Failure to detect a clonotype at a subsequent timepoint does not establish its biological disappearance.
- Transcriptional subtype annotations are marker-based and require further biological validation.
- Cross-subtype clonotype sharing does not establish directional cellular differentiation.
- Future analyses could incorporate additional participants, somatic hypermutation profiling, isotype-specific repertoire analysis, and more detailed clonal lineage reconstruction.

## Author

**Yuri Shin**

MSc Immunology of Infectious Diseases  
London School of Hygiene & Tropical Medicine

Research interests: single-cell immunology, immune repertoire analysis, computational biology, and translational immunology.

## Acknowledgements

This independent project uses publicly available data from GEO accession GSE175524. Credit is attributed to the original investigators for generating and making the dataset available.
