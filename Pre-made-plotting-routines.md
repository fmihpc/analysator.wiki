## General guidelines

A number of plotting routines are to be found within the `pt.plot` module. They have a number of user-definable options which can be set on the command line. Help for these routines is available on the command line by typing e.g. `pt.plot.plot_colormap?`

## plot_colormap

This is the basic 2-dimensional data plotting routine. Detailed instructions for [[plot_colormap]]. Sample use:

    pt.plot.plot_colormap(filename='/path/to/file/bulk.0001234.vlsv', var='proton/vg_rho', draw=1)

## plot_colormap3dslice

This is an extension of plot_colormap, used to plot two-dimensional slices of 3D AMR data. Detailed instructions for [[plot_colormap3dslice]]. Sample use:

    pt.plot.plot_colormap3dslice(filename='/path/to/file/bulk.0001234.vlsv', var='proton/vg_rho', draw=1, normal='y')

## plot_vdf

This routine plots slices or projections of a 3V velocity distribution function. Detailed instructions for [[plot_vdf]]. Sample use:

    pt.plot.plot_colormap(filename='/path/to/file/bulk.0001234.vlsv', cellid=[1], xy=1)

## plot_vdf_profiles

This routine plots line profile cuts across a 3V velocity distribution function.

