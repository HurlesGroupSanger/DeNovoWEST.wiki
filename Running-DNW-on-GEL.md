A few adjustments are needed when running DNW on GEL

### Conda environment file

Channels need to be prefixed by **conda** in *misc/conda/denovowest.yml* and *misc/conda/rpy2.yml*

```
channels:
- conda-conda-forge
- conda-bioconda
```