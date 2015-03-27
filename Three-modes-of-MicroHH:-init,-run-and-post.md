MicroHH has three different run modes: `init`, `run` and `post`. The run mode is specified when the executable is started:

    ./microhh init foo
    ./microhh run foo
    ./microhh post foo

The `init` mode is used to generate the initial fields that are required to run the case. This creates the `grid.0000000`, `fftwplan.0000000` and `time.0000000` file and the initial fields for all variables.

In the `run` mode the code integrates the equations from `starttime` to `endtime` and saves output and statistics at the requested time.

The `post` mode can be run to generate missing statistics, cross sections or field dumps from saved binary files. The post processing mode runs from `starttime` to `endtime` and works with steps of `postproctime`, that specifies the time difference between consecutive saved three-dimensional fields.