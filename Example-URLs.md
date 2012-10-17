Inspect a dataset ensuring data dimensions are interpretable. Also prints attribute data extracted from the dataset.

http://127.0.0.1:8000/inspect/uid/none?uri=/usr/local/climate_data/CanCM4/tas_day_CanCM4_decadal2000_r2i1p1_20010101-20101231.nc

Download a data snippet composed of the dataset's first temporal slice, first level (if applicable), and full spatial extent.

http://127.0.0.1:8000/snippet/uid/none/variable/tas?uri=/usr/local/climate_data/CanCM4/tas_day_CanCM4_decadal2000_r2i1p1_20010101-20101231.nc

Get a shapefile stored on the remote server.

http://127.0.0.1:8000/shp/state_boundaries

Simple overlay retrieving the grid cells intersecting a geometry set.

http://127.0.0.1:8000/uid/none/variable/tas/level/none/time/none/space/state_boundaries/operation/intersects/aggregate/false/output/keyed?uri=/usr/local/climate_data/CanCM4/tas_day_CanCM4_decadal2000_r2i1p1_20010101-20101231.nc

Simple overlay this time clipping and aggregating data to selection geometry.

http://127.0.0.1:8000/uid/none/variable/tas/level/none/time/none/space/state_boundaries/operation/clip/aggregate/true/output/keyed?uri=/usr/local/climate_data/CanCM4/tas_day_CanCM4_decadal2000_r2i1p1_20010101-20101231.nc

Extracting same variable from two files (rudimentary support).

http://127.0.0.1:8000/uid/none/variable/tas/level/none/time/none/space/state_boundaries/operation/clip/aggregate/true/output/keyed?uri=/usr/local/climate_data/CanCM4/tas_day_CanCM4_decadal2000_r2i1p1_20010101-20101231.nc|/usr/local/climate_data/CanCM4/tas_day_CanCM4_decadal2010_r2i1p1_20110101-20201231.nc

Perform calculations on data.

http://127.0.0.1:8000/uid/none/variable/tas/level/none/time/none/space/co_watersheds/operation/clip/aggregate/true/output/keyed?uri=/usr/local/climate_data/CanCM4/tas_day_CanCM4_decadal2000_r2i1p1_20010101-20101231.nc|/usr/local/climate_data/CanCM4/tas_day_CanCM4_decadal2010_r2i1p1_20110101-20201231.nc&calc=max_cons~max_cons_gte!threshold~305.372!operation~gte|max_cons~max_cons_lt!threshold~273.15!operation~lt|mean~mean_temp|std~std_temp&calc_grouping=month|year&calc_raw=false