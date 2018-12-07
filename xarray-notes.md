* xarray is n-dim Pandas with roots in physical sciences
* Adopts the netCDF canonical data model for self-describing datasets (xarray.Dataset)
* Like Pandas in the sense that it supports labels/names - but in more than two dimensions, and uses dimension _names_ as opposed to axis _numbers_ to join and combine and broadcast
* Like Numpy in the sense it is multi-dimensional, but again adds names 
* Core objects are
  * DataArray - note combination of DataFrame and ndarray in naming
  * Dataset - a catalog/dict of DataArray
* Importantly, xarray has robust support for converting its objects to and from a numpy ndarray or a pandas DataFrame or Series, providing compatibility with the full PyData ecosystem.
* xarray comes into Pandas where Panels used to be