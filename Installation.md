# Get Analysator

    Downloading a copy of the analysator toolset may be as simple as:
    `cd $HOME`
    `git clone git@github.com:fmihpc/analysator.git analysator`

    On certain computers, the target needs to be somewhere else (e.g. [[Vorna guide]])

# Install dependencies

## Ubuntu 14.04

    Analysator only requires a small selection of python libraries, namely matplotlib and numpy. Some legacy code paths also use MayaVi2 but those are no longer updated or supported.
    `sudo apt-get install -y python-matplotlib python-numpy ipython`

    iPython is recommended for debugging and ease of use.
    `sudo apt-get install -y ipython`


# Set pythonpath

    `echo "export PYTHONPATH=$PYTHONPATH:$HOME/analysator" >> ~/.bashrc`
    `export PYTHONPATH=$PYTHONPATH:$HOME/analysator`

# Test installation

    `ipython`
    `import pytools as pt`

## (Optional) Output of the test

`markusb@dx7-flafo-01:~$ ipython`
`Python 2.7.17 (default, Sep 30 2020, 13:38:04) `
`Type "copyright", "credits" or "license" for more information.`

`IPython 5.5.0 -- An enhanced Interactive Python.`
`?         -> Introduction and overview of IPython's features.`
`%quickref -> Quick reference.`
`help      -> Python's own help system.`
`object?   -> Details about 'object', use 'object??' for extra details.`

`In [1]: import pytools as pt`
`Using LaTeX formatting`
`Using matplotlib version 2.1.1`

`In [2]: `

