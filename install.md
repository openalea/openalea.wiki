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

## conda on Windows

[Conda Installation](https://conda.io/docs/user-guide/install/index.html). Follow instructions for Miniconda.

[Conda Download](https://conda.io/miniconda.html). Use the Python 2.7 based installation.

### Update conda
    conda update -y python conda

### Create an environment
    conda create -n openalea -y python=2.7
    source activate openalea # on Linux & Mac
    activate openalea # on Windows

### Install openalea
    conda install -y -c openalea openalea.sconsx openalea.visualea openalea.components openalea.oalab
    conda install -y -c openalea openalea.plantgl openalea.mtg openalea.lpy pyqglviewer



