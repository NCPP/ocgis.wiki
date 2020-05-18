# [Version 2.1.0](https://github.com/NCPP/ocgis/releases/tag/v2.1.0)

* Added support for three NetCDF metadata conventions. Parallel operations are supported for each format. UGRID and ESMF Unstructured Formats support multi-geometries (polygons sharing a unique identifier).
  * [SCRIP](http://oceans11.lanl.gov/trac/SCRIP/wiki/ScripUserGuide)
  * [UGRID (Unstructured Grid Format)](https://github.com/ugrid-conventions/ugrid-conventions)
  * [ESMF (Earth System Modeling Framework) Unstructured Format](http://www.earthsystemmodeling.org/esmf_releases/last_built/ESMF_refdoc/node3.html#SECTION03028200000000000000)
* Added [command line chunked regrid weight generation capability](http://ocgis.readthedocs.io/en/latest/cli.html#chunked-regrid-weight-generation) using ESMPy (ESMF’s Python interface). Chunked regrid weight generation uses a spatial decomposition to calculate regridding weights by breaking source and destination grids into smaller pieces (chunks). This allows arbitrarily high resolution grids to participate in regridding without depleting machine memory.
* Added support for concurrent parallel NetCDF writes if [`netCDF4-python`](https://github.com/Unidata/netcdf4-python) is built with parallel support (HDF5 and NetCDF libraries are also built with parallel support). This will result in considerable performance gains for IO-bound operations such as subsetting high resolution grid files.
* Added a joint NetCDF-GIS output format linking a NetCDF file to a GIS data file. This allows saving the output of spatially aggregating operations on multiple geometries into a single NetCDF file following the [CF discrete geometry conventions](http://cfconventions.org/cf-conventions/v1.6.0/cf-conventions.html#discrete-sampling-geometries). See the [NetCDF Output documentation](http://ocgis.readthedocs.io/en/latest/appendix.html#netcdf-output-headline) for additional information on this new format. Code contributed by David Huard from Ouranos.
* Added a [freeze-thaw calculation](http://ocgis.readthedocs.io/en/latest/computation.html#ocgis.calc.library.index.freeze_thaw.FreezeThaw) defined by events where freezing and thawing occurs once a threshold of degree days is reached. The index is useful to characterize wear on infrastructures such as roads. Code contributed by David Huard from Ouranos.
* Modified time dimension output from calculations to follow the input time dimension’s unlimited state. This maintains the same data structure as the input data. Output calculation files may then be concatenated along the unlimited dimension.
* Added support for writing string variables to NetCDF files.
* Added fancy index distributed slicing for integer and boolean slice bases. This allows variables to be sliced using exact indices (potentially nonmonotonic or unordered) in addition to sections. This is useful when selecting elements from unstructured grids where ordering does not follow a rectangular pattern.
* Added new argument to request datasets called [`rotated_pole_priority`](https://ocgis.readthedocs.io/en/latest/classes.html#requestdataset) for using spherical coordinates from rotated pole datasets if those coordinates are available. This avoids unnecessarily translating rotated coordinates.

## Known Issues Fixed in this Release

* The optional dependencies ESMPy (high-performance regridding) and ICCLIM (European Climate Assessment indices calculation) now support Python 3.

## Known Issues

* Testing revealed MPI code hangs with some MPI calls through “mpi4py” when using Python 3.5. It is recommended for users to use Python 2.7 or Python 3.6 for parallel operations.