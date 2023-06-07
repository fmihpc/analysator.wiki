This page summarizes how one can use the [yt library streamline tracing function](https://yt-project.org/doc/reference/api/yt.visualization.streamlines.html) with Vlasiator data. This tutorial page is based on the [relevant section of the 3D magnetopause identification script](https://github.com/fmihpc/analysator/blob/master/scripts/magnetopause3d.py#L204).

# Installing yt
As in [Vorna guide](https://github.com/fmihpc/analysator/wiki/Vorna-guide/) one can pip-install yt, assuming you have the relevant python version/module/environment loaded
```
export PYTHONUSERBASE=/proj/$USER/.local
export PYTHONPATH=$PYTHONPATH:/proj/$USER/.local
pip3 install yt --cache-dir /proj/$USER/.cache --user
```

# Reading in data
[yt can load data on a uniform grid very simply](https://yt-project.org/doc/examining/generic_array_data.html), you need to provide it the data in a dictionary, each component in one entry as a numpy array, as well as a bounding box. Use `f.read_variable()` for a uniform grid case, or upsample to a fine grid using e.g. `f.read_variable_as_fg()` to map an AMR grid to the fg grid.

Once you have the components in the dictionary, you [load the data](https://github.com/fmihpc/analysator/blob/master/scripts/magnetopause3d.py#L282) into `yt` with
```
    yt_dataset = yt.frontends.stream.load_uniform_grid(
        data, # data dictionary
        sizesfs, # number of points per dimension
        bbox=np.array([[boxcoords[0], boxcoords[1]],
                    [boxcoords[2],boxcoords[3]],
                    [boxcoords[4],boxcoords[5]]])) # bounding box (determines coordinate system)
```

# Tracing lines
Prepare a numpy array of seed points in the coordinate system defined by your `bbox`, when you have that ready you can [call the setup function](https://github.com/fmihpc/analysator/blob/master/scripts/magnetopause3d.py#L291) before [calling the tracing function itself](https://github.com/fmihpc/analysator/blob/master/scripts/magnetopause3d.py#L295). The latter takes time and displays so on the command line. You get the `streamline_pos` (in our example) object that contains the `streamline_pos.streamlines` object that can be iterated over, each element corresponding to the next seed. `streamline_pos.streamlines[s]` contains the array of consecutive coordinates along the streamline, which you can use or export. Some cleaning up e.g. of `[0,0,0]` entries [can be done](https://github.com/fmihpc/analysator/blob/master/scripts/magnetopause3d.py#L301).