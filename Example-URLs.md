Inspect a dataset ensuring data dimensions are interpretable. Also prints attribute data extracted from the dataset.

http://127.0.0.1:8000/inspect/uid/none?uri={uri}

Download a data snippet composed of the dataset's first temporal slice, first level (if applicable), and full spatial extent.

http://127.0.0.1:8000/snippet/uid/none/variable/{variable}?uri={uri}

Get a shapefile stored on the remote server.

http://127.0.0.1:8000/shp/co_watersheds

Simple overlay retrieving the grid cells intersecting a geometry set.

http://127.0.0.1:8000/uid/none/variable/{variable}/level/none/time/{time}/space/co_watersheds/operation/intersects/aggregate/false/output/shp?uri={uri}'