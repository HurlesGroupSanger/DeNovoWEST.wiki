🚧 **Under Development**: This page documents features in **DeNovoWEST 2.0**, which is not yet finalized.

A few adjustments are needed when running DNW on GEL

### Conda environment file

Channels need to be prefixed by **conda** in *misc/conda/denovowest.yml* and *misc/conda/rpy2.yml*

```
channels:
- conda-conda-forge
- conda-bioconda
```

### Bcftools

Make sure that you have bcftools >= 1.19 installed

### LSF

Edit the *lsf.conf* file : 
- adapt the clusterOptions `-P yourgroupname`
- add `queue = 'short'` in the *process* block

### Nextflow
If running nextflow >= 22, add `conda.enabled = true` at the top of your main configuration file (e.g. nextflow.config.annotate)


