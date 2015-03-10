In order to visualize or analyze three dimensional data or cross-sections, it is often convenient to convert the files to NetCDF format. In order to do so, we have provided three scripts in the `python/` directory:
* `3d_to_nc.py` to convert the three dimensional data,
* `xycross_to_nc.py` and `xzcross_to_nc.py` to convert the cross-sections.

Copy the script to the directory of the binary files and edit the block that contains the settings. Keep in mind that the files have the endianness of the supercomputer that has produced the binary files.