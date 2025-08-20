🚧 **Under Development**: This page documents features in **DeNovoWEST 2.0**, which is not yet finalized.

# Getting Started

This guide walks you through the fastest way to install and run `denovowest` using conda and Nextflow.

## Requirements
- Nextflow 23.10
- conda (or Singularity/Docker — see [Installation](Installation) for details)

## Quick Install (via conda)

Install the `denovowest` conda environment
```bash
git clone https://github.com/HurlesGroupSanger/DeNovoWEST.git
cd DeNovoWEST
git checkout develop 
conda env create -f misc/conda/denovowest.yml
```

Add the environment path to the configuration file
```bash
env_path=$(conda info --envs | grep 'denovowest$' | awk '{print $NF}')
sed -i "s|def denovowestEnvLocation = \".*\"|def denovowestEnvLocation = \"$env_path\"|" nextflow/conf/local.conf
```


## Quick Run

Run the full workflow on the toy dataset
```bash
cd nextflow
nextflow run denovowest.nf -c nextflow.config.full
```

Results will be written to `nextflow/test/out/full`

For more installation methods and advanced configuration, see the [Installation](Installation) page.