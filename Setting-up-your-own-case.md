Every case that MicroHH runs needs an `.ini` file in which the required options are set. Let us assume our case is called `foo`, thus a file named `foo.ini` needs to be created.

Then, each required field that can be initialized from a profile needs to be added to a file called `foo.prof`, in the following format. The leftmost column contains the grid information, described by the height of the grid centers, followed by other variables. Imagine we initialize the grid and one variable named `th`. Our file looks like:

             z                    th         
    5.00000000000000E+01 3.00150000000000E+02
    1.50000000000000E+02 3.00450000000000E+02
    2.50000000000000E+02 3.00750000000000E+02
    3.50000000000000E+02 3.01050000000000E+02
    ... and so it continues

When the model is initialized with `./microhh init foo`, the executable reads the fields from `foo.prof`. In case the requested field is not found, the model initialized the field to zeros:

`WARNING no profile data for variable "u", values set to zero`

MicroHH can also work with time varying input variables. This is currently implemented for the surface boundary conditions. Setting the time varying values requires a file named `foo.prof` that describes the values of the fields at different time steps in the following way:

       t     sbot[th]
       0.        0.0
    3600.        0.1
    7200.        0.2

In case of time varying profiles, for instance for large-scale advection or geostrophic wind, a separate file per variable needs to be made with the extention `.timeprof`, for instance `thls.timeprof`:

              z               0.      3600.     7200.               
    5.00000000000000E+01   -2.0E-5      0.     3.0E-5
    1.50000000000000E+02   -2.0E-5      0.     3.0E-5
    2.50000000000000E+02   -2.0E-5      0.     3.0E-5
    3.50000000000000E+02   -2.0E-5      0.     3.0E-5
    ... and so it continues 

In this file, the leftmost column describes the grid, and the subsequent columns contain the values at different times.

Make sure to check all `WARNING` statements when running `./microhh init foo`!




