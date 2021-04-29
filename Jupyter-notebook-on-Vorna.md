# IT4sci Jupyter notebook interface

University of Helsinki IT4SCI has introduced a (beta-version) Jupyter notebook interface. It can be found at [https://hub.cs.helsinki.fi](https://hub.cs.helsinki.fi) and **can be accessed only from the internal network or using a VPN.**

1. Log in with your UH credentials
2. Launch a compute task (e.g. 1 day Vorna - make sure you select a task with enough memory). Launching and contacting the server can take some time, so be patient.
3. Using the file interface button on the left-hand-side, navigate to your home directory (or to another directory where you have write access to)
4. Click on `New Launcher` - `Notebook` - `Python3`
5. Now you should have a Python notebook with a title something like `UntitledXX.ipynb` with a command line. Type `import pytools as pt` and start using Analysator!

NB: A command (cell) is submitted with `shift+Enter`

## No LaTeX support
The Jupyter environment does not currently include a LaTeX installation, so you should either include `export PTNOLATEX=1` in your Vorna `~/.bashrc` or before importing pytools, write
```
import os
os.environ['PTNOLATEX'] = '1'
```

## Optional: Changing the notebook backend
By default, the Python3 notebook uses an `inline` backend which creates simple static plots. Alternatively, before importing pytools, you can activate more interactive backends such as `%matplotlib widget` or `%matplotlib ipympl` (for re-scalable and rotatable 3D plots)