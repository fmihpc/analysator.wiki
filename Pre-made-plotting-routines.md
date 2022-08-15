## General guidelines

A number of plotting routines are to be found within the `pt.plot` module. They have a number of user-definable options which can be set on the command line. Help for these routines is available on the command line by typing e.g. `pt.plot.plot_colormap?`

## plot_colormap

This is the basic 2-dimensional data plotting routine. Detailed instructions for [[plot_colormap]]. Sample use:

    pt.plot.plot_colormap(filename='/path/to/file/bulk.0001234.vlsv', var='proton/vg_rho', draw=1)


<details>
<summary>Example Code </summary>

```
import pytools as pt

# Defining source and output file locations
run = 'BCH'
dim = '2D'
bulk = 'bulk'
bulkLocation = '/wrk/group/spacephysics/vlasiator/{}/{}/bulk/'.format(dim, run)
fluxLocation = '/wrk/group/spacephysics/vlasiator/{}/{}/flux/'.format(dim, run)
outputLocation = './'

j = 4000            # time step (*2?)
bulkname = '{}.{}.vlsv'.format(bulk,str(j).zfill(7))       # Bulk file name

pt.plot.plot_colormap(filename=bulkLocation+bulkname,var='Temperature',boxre=[-7,13,-10,10],run=run,colormap='hot_desaturated',vmin=5e5,vmax=5e8,step=j,outputdir=outputLocation,outputfile='test_colormap_{}_{}.png'.format(run,j),fluxdir=fluxLocation,fluxlines=6,Earth=1)
```

</details>

![test_colormap_BCH_4000](https://user-images.githubusercontent.com/85937369/184535908-58c469a2-5a77-4e00-807c-aabe5b3f105a.png)

## plot_colormap3dslice

This is an extension of plot_colormap, used to plot two-dimensional slices of 3D AMR data. Detailed instructions for [[plot_colormap3dslice]]. Sample use:

    pt.plot.plot_colormap3dslice(filename='/path/to/file/bulk.0001234.vlsv', var='proton/vg_rho', draw=1, normal='y')

<details>
<summary>Example Code</summary>

```
import pytools as pt

# Defining source and output file locations
run = 'EGL'
dim = '3D'
bulk = 'bulk1.egl'
bulkLocation = '/wrk/group/spacephysics/vlasiator/{}/{}/bulk/'.format(dim, run)
fluxLocation = '/wrk/group/spacephysics/vlasiator/{}/{}/flux/'.format(dim, run)
outputLocation = './'

#plot paramteers
normal = 'y'              # x-z plot
cutpoint = 0              # y=0 plane
streamlines = 'vg_b_vol'  # overplot magnetic field
j=800
bulkname = '{}.{}.vlsv'.format(bulk,str(j).zfill(7))       # Bulk file name


pt.plot.plot_colormap3dslice(filename=bulkLocation+bulkname,var='proton/vg_rho', boxre=[-15,15,-15,15], normal =normal, run=run,colormap='plasma',vmin=5e5,vmax=2e7,step=j,outputdir=outputLocation,outputfile='test_colormap_3dslice_rho_{}eq{}_{}_{}.png'.format(normal,cutpoint, run, j), Earth=1, streamlines = streamlines, cutpointre=cutpoint)
```

</details>

![test_colormap_3dslice_rho_yeq0_EGL_800](https://user-images.githubusercontent.com/85937369/184535926-f5ca2b95-a15d-484a-b51d-9b9f0b986841.png)

## plot_threeslice


<details>
<summary>Example Code</summary>

```
import pytools as pt

# Defining source and output file locations
run = 'EGL'
dim = '3D'
bulk = 'bulk1.egl'
bulkLocation = '/wrk/group/spacephysics/vlasiator/{}/{}/bulk/'.format(dim, run)
fluxLocation = '/wrk/group/spacephysics/vlasiator/{}/{}/flux/'.format(dim, run)
outputLocation = './'
j=857                       #EGL --- pressure pulse arrival time
bulkname = '{}.{}.vlsv'.format(bulk,str(j).zfill(7))

pt.plot.plot_threeslice(filename=bulkLocation+bulkname, var ='proton/vg_rho', colormap = 'plasma', vmin = 1e4,vmax=5e6, step=j, outputdir=outputLocation,outputfile='test_threeslice_{}_{}.png'.format(run,j), Earth=1,cutpointre=[0,0,0], slices='yz' )
```

</details>

![test_threeslice_EGL_857](https://user-images.githubusercontent.com/85937369/184539525-c6ba6366-093e-4fb4-8168-697871de09dc.png)


## plot_vdf

This routine plots slices or projections of a 3V velocity distribution function. Detailed instructions for [[plot_vdf]].

<details>
<summary>Example Code **(needs troubleshooting)**</summary>

```
import pytools as pt

# Defining source and output file locations
run = 'EGL'
dim = '3D'
bulk = 'bulk1.egl'
bulkLocation = '/wrk/group/spacephysics/vlasiator/{}/{}/bulk/'.format(dim, run)
fluxLocation = '/wrk/group/spacephysics/vlasiator/{}/{}/flux/'.format(dim, run)
outputLocation = './'
f=pt.vlsvfile.VlsvReader(bulkLocation+bulkname)

# Axis limits for VDF plots [in m/s]
VDFlim = 1e6
fmax = 1e-7
fmin = 1e-20
#setThreshold = 1e-20

#find simulation cell near specified x,y,z coordinates
R_EARTH = 6.371e6
x = -10 * R_EARTH
y = 0 * R_EARTH
z = 0 * R_EARTH
cidrequest = f.get_cellid([x*R_EARTH, y*R_EARTH, z*R_EARTH])
cid = plot_vdf.getNearestCellWithVspace(f, cidrequest)
j = 1000
bulkname = '{}.{}.vlsv'.format(bulk,str(j).zfill(7))       # Bulk file name

pt.plot.plot_vdf(filename=bulkLocation+bulkname,cellids=[cid],box=[-VDFlim,VDFlim,-VDFlim,VDFlim],xy=1,fmin=fmin,fmax=fmax,axisunit=6,colormap='nipy_spectral',cbulk=None, slicethick=0, outputdir=outputLocation, outputfile='test_vdf_xy_{}_{}_{}_x{}y{}z{}.png'.format(run,j,cid, x, y, z))
```

</details>

![test_vdf_xy_EGL_1000_11385_x-63710000 0y0 0z0 0](https://user-images.githubusercontent.com/85937369/184540166-8606c64c-b69e-4452-a44d-3f21150f974c.png)


## plot_vdf_profiles

This routine plots line profile cuts across a 3V velocity distribution function.