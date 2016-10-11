# Tricks needed to run Analysator analysis tools on (Cray) compute nodes

## Matplotlib
Matplotlib wants to talk to the DISPLAY, which fails. Use `import matplotlib` and `matplotlib.use('Agg')` before loading Analysator modules.

## $HOME on Cray
`os.path` will fail in parts as `$HOME` is not visible to the compute nodes. Redefine `$HOME` in your job script e.g. to your current directory. It will create some `.config`, `.cache` and `.fontconfig` directories there though.

## Example job script

Request one node for 24 hours:

    #!/bin/bash
    #PBS -N analysis
    #PBS -l nodes=1
    #PBS -l walltime=24:00:00
    #PBS -W umask=007
    module load Python
    export PYTHONPATH=/lustre/tmp/vlasiator/analysator
    export HOME_OLD=$HOME
    export HOME=$PBS_O_WORKDIR
    cd $HOME
    aprun -n 1 -d 20 python you_python_script.py
