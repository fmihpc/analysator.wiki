Access to Vlasiator output .vlsv files is handled through the Vlsvreader class.

## VlsvReader

    f=pt.vlsvfile.VlsvReader("/path/to/simulation/bulk.0001234.vlsv")

## Reading in variables

    rho = vlsvReader.read_variable('proton/vg_rho')
