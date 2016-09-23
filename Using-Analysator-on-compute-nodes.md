# Tricks needed to run Analysator analysis tools on (Cray) compute nodes

## Matplotlib
Matplotlib wants to talk to the DISPLAY, which fails. Use `import matplotlib` and `matplotlib.use('Agg')` before loading Analysator modules.

## $HOME on Cray
`os.path` will fail in parts as `$HOME` is not visible to the compute nodes. Redefine `$HOME` in your job script e.g. to your current directory. It will create some `.config`, `.cache` and `.fontconfig` directories there though.