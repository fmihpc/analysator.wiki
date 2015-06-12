# Get Analysator

    cd $HOME
    git clone git@github.com:fmihpc/analysator.git analysator


# Install dependencies

## Ubuntu 14.04

    sudo apt-get install -y python-matplotlib python-numpy python-scipy ipython mayavi2


# Put pythonpath

    echo "export PYTHONPATH=$PYTHONPATH:$HOME/analysator" >> ~/.bashrc
    export PYTHONPATH=$PYTHONPATH:$HOME/analysator


# Test installation

    ipython
    import pytools as pt

## (Optional) Output of the test

    otto@vlasiator-Latitude-E6420:~/analysator$ ipython
    Python 2.7.6 (default, Mar 22 2014, 22:59:56)
    Type "copyright", "credits" or "license" for more information.
    IPython 1.2.1 -- An enhanced Interactive Python.
    ?
    -> Introduction and overview of IPython’s features.
    %quickref -> Quick reference.
    help
    -> Python’s own help system.
    object?
    -> Details about ’object’, use ’object??’ for extra details.
    In [1]: import pytools as pt
    In [2]:
