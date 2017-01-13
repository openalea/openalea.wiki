# Installation

## pip

OpenAlea depends on OpenAlea.Deploy and may depends on OpenAlea.SConsX:

`pip install --upgrade git+https://github.com/openalea/deploy#egg=OpenAlea.Deploy`

`pip install --upgrade git+https://github.com/openalea/sconsx#egg=OpenAlea.SConsX`


## conda

    export LC_ALL=C.UTF-8
    exoprt LANG=C.UTF-8

### Install miniconda on Linux ([Miniconda install](http://conda.pydata.org/miniconda.html))

    wget -O miniconda.sh \
      https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh \
      && bash miniconda.sh -b -p $HOME/miniconda \
    && rm miniconda.sh

    export PATH="$HOME/miniconda/bin:$PATH"

### Update conda
    conda update -y python conda

### Create an environment
    conda create -n openalea -y python
    source activate openalea
### Install openalea
    conda install -y -c openalea openalea.sconsx openalea.visualea openalea.components
    conda install -y -c openalea vplants.plantgl openalea.mtg vplants.lpy pyqglviewer

### Install Python packages and Caribu
    conda install -y -c r rpy2
    conda install -c conda-forge -y numpy scipy pandas matplotlib
    conda install -y -c openalea alinea.caribu

