* Bound headers prefixed with `<bounds variable name>_<index>`.
* Removed unique identifier values in iterators. Unique user geometry identifiers are still included.
* Removed ``RequestDatasetCollection``.
* Remove ``alias`` attributes.
* Default unique identifier for no geometry changed from `1` to `None`.
* `Inspect` object removed. Use `inspect` method on request dataset.
* Metadata files no longer written by default. These can be enabled by setting `add_auxiliary_files` to `True`.
* Default coordinate system changed to spherical.
* Removed `headers` argument to operations. Tabular structure has been streamlined. Other output formats are preferred for large data conversions.
* Unique identifier removed as default property of all variable objects. Results in unique geometry identifiers (not user selection geometry) being unique within a subset.
* Calculation keys and aliases removed tabular outputs.
* Data masking no longer checked during a subset operation. This removes the check for all data is masked.
* Logs now output in "logs" directory inside output directory.
* Masked values in tabular formats are now set to None to avoid masked ambiguity.
* Removed `RequestDataset` inspect as dictionary.
* Removed UGRID conversion. Use `ugrid-tools` to convert to ESMF Unstructured.
* Search radius multiplier is now set to None by default.