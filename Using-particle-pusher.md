# Setup

    cd ~/vlasiator
    make particle_post_pusher

# Using the particle pusher interface

    ipython
    f = pt.vlsvfile.VlasiatorReader('bulk.0002000.vlsv')
    grid = pt.grid.Particlepusherinterface(f, 'rho', "/home/otto/vlasiator/particle_post/pusher")

# Using the particle pusher options

In the args field:

    30 --particles.mode analysator --particles.start_time 1002 --particles.end_time 1004 --particles.input_dt 0.5 --particles.dt 0.004

