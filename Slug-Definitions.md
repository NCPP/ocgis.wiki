"Slugs" are keywords in a URL having a static location and a human readable form ([more explanation](http://en.wikipedia.org/wiki/Slug_(web_publishing)). In other words, for a unique URL structure the "slug" will always be in the same location and be bookended by "/". In an OpenClimateGIS URL, slugs are used in the following manner:

> .../slug1/slug1 argument/slug2/slug2 argument/...

The standard data request URL form for spatial, temporal, and level subsetting is:

> .../**uid**/1/**variable**/tmp/**level**/none/**time**/2012-1-1|2061-12-31/**space**/39.96|-105.39|40.11|-105.12/**operation**/clip/**aggregate**/true/**output**/shp

## uid

An integer identifier for a dataset address stored in the OpenClimateGIS database. If set to "none", then the address provided in the "uri" query parameter is used (see below).
* .../uid/1/...
* .../uid/none/...

## Example Using UID (currently not supported)
