🚧 **Under Development**: This page documents features in **DeNovoWEST 2.0**, which is not yet finalized.

# Usage Guide

This guide explains how to customize the Nextflow configuration file for running the `denovowest` workflow.

If you would like more details about the methods and rationale underlying these options, please refer to the [Background](Background) page.


## Workflow Overview

The `denovowest` workflow consists of several modules, each responsible for a specific analysis step:

- **Rates file creation**
- **Rates and DNM file annotation**
- **DNM enrichment test**
- **DNM clustering test**

You can enable or disable modules by setting the corresponding flags in the `params` dictionary (all flags are *false* by default):

```bash
create_rates = true
annotate_dnm = true
annotate_rates = true
run_enrichment = true
run_clustering = true
```

Some parameters are shared across modules, while others are module-specific and organized into dedicated subsections of the `params` dictionary.


## Shared Parameters

Set these *basedir* and *run_name* parameters **before** the `params` dictionary:

```bash
params.basedir = "test"
params.run_name = "annotation"

workDir = "${params.basedir}/work/${params.run_name}"
params.outdir = "${params.basedir}/out/${params.run_name}"
```

💡 Tip : You can keep the same *basedir* for all your analysis and only change the *run_name* when experimeting different approaches (e.g. *kmer* vs *roulette* mutation rate model)

Set these parameters at the top level of the `params` dictionary:

| Parameter        | Type | Description                  |
|------------------|------|------------------------------|
| `dnm`            | str  | Path to the observed DNM file|
| `rates`          | str  | Path to the rates file       |
| `gff`            | str  | Path to the GFF file         |
| `genome_fasta`   | str  | Path to the FASTA file       |


## Module-Specific Parameters

### Rates File Creation (`params.rates_creation`)

| Parameter | Type | Allowed Values                | Default | Description                                               |
|-----------|------|------------------------------|---------|-----------------------------------------------------------|
| `path`    | str  | —                            | —       | Path to the gnomAD trinucleotide model or Roulette folder |
| `model`   | str  | `kmer`, `roulette`, `carlson`| `kmer`  | Mutation rate model to use                                |

---


### Annotation (`params.annotation`)

You can specify multiple annotation sources (e.g., CADD + VCF). For the **custom** and **VCF** options, up to three sources may be selected.

| Parameter             | Type | Description                                                      |
|-----------------------|------|------------------------------------------------------------------|
| `cadd_file`           | str  | Path to the CADD archive                                         |
| `dbnsfp.database`     | str  | Path to the dbNSFP archive                                       |
| `dbnsfp.columns`      | str  | List of columns to extract from dbNSFP (comma separated)         |
| `dbnsfp.columns_file` | str  | Path to a file listing columns to extract from dbNSFP            |
| `custom.path`         | str  | Path to a file containing annotations in TSV format              |
| `custom.columns`      | str  | List of columns to extract from the custom file (comma separated)|
| `custom.columns_file` | str  | Path to a file listing columns to extract from the custom file   |
| `vcf.path`            | str  | Path to a VCF file containing annotations in the INFO field      |
| `vcf.columns`         | str  | List of annotations to extract from the INFO field (comma separated)|
| `vcf.columns_file`    | str  | Path to a file listing annotations to extract from the INFO field|

**Example:**

```groovy
annotation {
  custom = [
    "itan": [
      "path": "Itan_missense_full_annotations.tsv.gz",
      "columns_file": "Itan_annotations_to_keep_101024.csv"
    ]
  ]

  vcf = [
    "cosmic": [
      "path": "Cosmic_GenomeScreensMutant_Normal_v101_GRCh38.vcf.gz",
      "columns": "GENOME_SCREEN_SAMPLE_COUNT"
    ],
    "popeve": [
      "path": "popevemap.vcf.gz",
      "columns": "popEVE,EVE,ESM1v"
    ]
  ]
}
```
If `columns` and `columns_file` are not provided, all columns are extracted from the source.

---

### Enrichment (`params.enrichment`)

| Parameter                | Type | Allowed Values         | Default    | Description                                                                 |
|--------------------------|------|-----------------------|------------|-----------------------------------------------------------------------------|
| `nmales`                 | int  | —                     | —          | Number of male individuals in the cohort                                    |
| `nfemales`               | int  | —                     | —          | Number of female individuals in the cohort                                  |
| `runtype`                | str  | `ns`, `mis`, `both`   | `ns`       | Run enrichment test for all coding variants, missense only, or both         |
| `score`                  | str  | —                     | —          | Column to use in the rates and DNM file to retrieve variant scores          |
| `nsim`                   | int  | —                     | 10000000   | Number of simulations                                               |
| `impute_missing_scores`  | bool | —                     | false      | Impute missing variant scores by taking the median of similar variants in the same gene |

---

### Clustering (`params.clustering`)

| Parameter            | Type | Allowed Values           | Default | Description                                 |
|----------------------|------|-------------------------|---------|---------------------------------------------|
| `runtype`            | str  | `linear`, `3D`, `both`  | `3D`    | Run clustering test in linear, 3D, or both |
| `protein_structures` | str  | —                       | —       | Path to the AlphaFold archive               |


## Example Configurations

Several example configurations are provided in the `nextflow` directory. Use them as templates or starting points for your own analysis.
