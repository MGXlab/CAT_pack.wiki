CAT pack (v7.0.0b0) requires Python 3.11 or newer. CAT pack has been tested on Linux (Ubuntu 24), and the tools are expected to run on macOS.

## Install via CONDA
You need a conda-compatible package manager (currently either [pixi](https://pixi.sh/), [conda](https://docs.conda.io/projects/conda), or [micromamba](https://mamba.readthedocs.io/)) and the Bioconda channel already activated (see [Usage](https://bioconda.github.io/index.html#bioconda-setup)). Below is shown how how to install with conda (for micromamba and mamba, commands are the same as with conda, just replace 'conda' with e.g. 'mamba').

With [conda](https://conda.io/) installed and the Bioconda channel set up (see [Usage](https://bioconda.github.io/index.html#bioconda-setup)), to install into an existing and activated environment, run:
```bash
conda install cat_pack -c bioconda -c conda-forge
```
Alternatively, to install into a new environment, run:
```bash
conda create -n envname cat_pack -c bioconda -c conda-forge
```
with `envname` being the name of the desired environment.

## Install via pip
To install CAT pack via pip, run:
```bash
python -m pip install cat-pack
```
If run on an externally managed server or cluster. A virtual environment is highly recommended (and sometimes required) you can do that by running:
```bash
python -m venv .venv
source .venv/bin/activate
```
Then run:
```bash
python -m pip install cat-pack
```
To check if the installation is successful run:
```bash
CAT_pack --version
```

## Dependencies and where to get them
If you have installed CAT pack via pip install, you will also need to install the following dependencies (not required for conda installation).

* DIAMOND (default aligner), https://github.com/bbuchfink/diamond.

* MMseqs2 (alternative aligner), https://github.com/soedinglab/MMseqs2.

RAT further requires (not needed for CAT and BAT):

>Use either BWA or BWA-MEM2 when mapping reads. We recommend BWA-MEM2 due to its speed increase. No mapper is required when supplying existing mappings.
* BWA, https://github.com/lh3/bwa. OR
* BWA-MEM2, https://github.com/bwa-mem2/bwa-mem2

* SAMtools, http://www.htslib.org/download/.


For MMseqs2 GPU searches, install the optional Python dependency:

```bash
python -m pip install 'cat-pack[gpu]'
```
For further GPU setup, see [MMseqs2 GPU search](Aligners-and-performance.md#mmseqs2-gpu-search).


Put the executables on your `PATH` or supply their paths with `--path_to_diamond`, `--path_to_mmseqs`, `--path_to_bwa`, or `--path_to_samtools` on commands that use them.

If the executables are on your `PATH` you can check the dependencies by running:
```bash
CAT_pack --check_dependencies
```

