# Installation

## conda on Linux and Mac OS X

    export LC_ALL=C.UTF-8
    export LANG=C.UTF-8

### Install miniconda on Linux ([Miniconda install](http://conda.pydata.org/miniconda.html))

    wget -O miniconda.sh \
      https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh \
      && bash miniconda.sh -b -p $HOME/miniconda \
    && rm miniconda.sh

    export PATH="$HOME/miniconda/bin:$PATH"

### Install miniconda on Mac ([Miniconda install](http://conda.pydata.org/miniconda.html))

    curl https://repo.continuum.io/miniconda/Miniconda2-latest-MacOSX-x86_64.sh\
      -o miniconda.sh \
      && bash miniconda.sh -b -p $HOME/miniconda \
    && rm miniconda.sh

    export PATH="$HOME/miniconda/bin:$PATH"

### Update conda
    conda update -y python conda

### Create an environment
    conda create -n openalea -y python=2.7
    source activate openalea
### Install openalea
    conda install -y -c openalea openalea.sconsx openalea.visualea openalea.components
    conda install -y -c openalea openalea.plantgl openalea.mtg openalea.lpy pyqglviewer

### Install Python packages and Caribu
    conda install -y -c r rpy2
    conda install -c conda-forge -y numpy scipy pandas matplotlib


