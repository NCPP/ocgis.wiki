"Slugs" are keywords in a URL having a static location and a human readable form ([more explanation](http://en.wikipedia.org/wiki/Slug_(web_publishing)). In other words, for a unique URL structure the "slug" will always be in the same location and be bookended by "/". In an OpenClimateGIS URL, slugs are used in the following manner:

> .../slug1/slug1 argument/slug2/slug2 argument/...

The standard data request URL form for spatial, temporal, and level subsetting is:

> .../**uid**/../**variable**/../**level**/../**time**/../**space**/../**operation**/../**aggregate**/../**output**/..

Some slugs may optionally take multiple arguments. Arguments are separated by the bar "|" in all cases. Slugs that may be enumerated are noted as such. _Ordering_ is enforced for enumerated arguments such that the first argument in a slug parameter maps to the first argument in another slug parameter.

## uid

An integer identifier for a dataset address stored in the OpenClimateGIS database. If set to "none", then the address provided in the "uri" query parameter is used (see Query Parameter Definitions).

> .../uid/1/...  
> .../uid/1|2/...  
> .../uid/none/...  

## variable

Name of the variable to subset.

> .../variable/tmp/...  
> .../variable/tmp|rh/...  

## level

Level or level range to pull from the data. If "none" is provided and the variable has multiple levels, all levels are returned.

> .../level/1/...  
> .../level/1-2/...  
> .../level/none/...  

## time

Time range to select (inclusive). If "none" is provided, all time points are selected. Note: a bar is used in the argument but it is not enumerated.

> .../time/2012-10-01|2012-12/31/...  
> .../time/none/...  

## space

Spatial selection argument. This comes in two form with a "none" argument returning all data:  

    1. min x|min y|max x|max y :: Bounding box coordinates.  
    2. key :: String key to a dataset stored in OpenClimateGIS.  

> .../39.96|-105.39|40.11|-105.12/...  
> .../co_watersheds/...  
> .../none/...  

## operation

The spatial selection method used to subset dataset geometries.

    1. intersects :: Requires the selection geometry to overlap the target geometry.
    2. clip :: Performs a full intersection of the selection and target geometry.

> .../operation/intersects/...  
> .../operation/clip/...  

## aggregate

In the case of "true", union dataset geometries. Data associated with geometries is weighted during aggregation according the area of a grid cell. Weights are normalized such that the maximum area of the set is one.

> .../aggregate/true/...  
> .../aggregate/false/...  

## output

The output format. Currently, the following formats are supported:

    * meta :: OpenClimateGIS metafilee describing the operation to be performed. No data is touched during its generation.
    * shpidx :: ESRI shapefile containing only target dataset geometries.
    * shp :: ESRI shapefile containing geometries and extracted data.
    * csv :: Comma Separated Value file.
    * keyed :: Linked CSV files with a "shpidx".