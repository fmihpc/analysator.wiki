# Load module

module load mayavi2

# Put pythonpath

**replace $HOME/analysator**

    export PYTHONPATH=${PYTHONPATH}:${HOME}/analysator

# Launch to see if it works

    ipython
    import pytools

