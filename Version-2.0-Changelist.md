* Bound headers prefixed with `<bounds variable name>_<index>`.
* Removed unique identifier values in iterators. Unique user geometry identifiers are still included.
* Removed ``RequestDatasetCollection``.
* Remove ``alias`` attributes.
* Default unique identifier for no geometry changed from `1` to `None`.
* `Inspect` object removed. Use `inspect` method on request dataset. Data-intensive attributes (time extents) removed from metadata descriptor file.