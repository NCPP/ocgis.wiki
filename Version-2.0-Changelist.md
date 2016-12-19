* Bound headers prefixed with `<bounds variable name>_<index>`.
* Removed unique identifier values in iterators. Unique user geometry identifiers are still included.
* Removed ``RequestDatasetCollection``.
* Remove ``alias`` attributes.
* Default unique identifier for no geometry changed from `1` to `None`.
* `Inspect` object removed. Use `inspect` method on request dataset.
* Metadata files no longer written by default. These can be enabled by setting `add_auxiliary_files` to `True`.
* Default coordinate system changed to spherical.
* Header names in tabular output formats are no longer capitalized. The `headers` rename map may be used to modify to the output tabular format structure.
* `headers` argument to change to dictionary mapping.
* Unique identifier removed as default property of all variable objects. Results in unique geometry identifiers (not user selection geometry) being unique within a subset.
* Calculation keys and aliases removed tabular outputs.