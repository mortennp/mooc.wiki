* Bookmark: “Essential Basic Functionality”

* DataFrame contains Series contains scalars.
* Philisophically meant to assign more meaning (rows and columns) to indices than Numpy (axes).
* Immutability favored by API, but value-mutation is possible, except for size of Series.
* data alignment is intrinsic. The link between labels (index) and data will not be broken unless done so explicitly by you.
* Deep support for creating date ranges and time series, incl. fill-forward etc. for missing values, and stat functions such as pct_change, cov, corr, rank and windowing functions.
* Accelerated with numexpr and bottleneck libraries (are they installed?)
* Series acts very similarly to a ndarray, and is a valid argument to most NumPy functions. However, operations such as slicing will also slice the index.
* A key difference between Series and ndarray is that operations between Series automatically align the data based on label. Thus, you can write computations without giving consideration to whether the Series involved have the same labels.
* To construct a DataFrame with missing data, we use np.nan to represent missing values. Alternatively, you may pass a numpy.MaskedArray as the data argument to the DataFrame constructor, and its masked entries will be considered missing.
* Series and DataFrames can be constructed from lists, dicts, ndarrays, other Series/DataFrames…
* Columns can be created by simple assignment into new Series name, and popped with pop or (keyword) del.
* If inserting a Series with own index it will be confirmed to DataFrame’s existing index.
* .assign is similar to dplyr’s mutate.
* Data alignment between DataFrame objects automatically align on both the columns and the index (row labels). Again, the resulting object will have the union of the column and row labels.
* Add, sub, mul, div can be broadcast to index or columns depending on axis param.

* The basics of indexing are as follows:
  * Operation	Syntax	Result
  * Select column	df[col]	Series
  * Select row by label	df.loc[label]	Series
  * Select row by integer location	df.iloc[loc]	Series
  * Slice rows	df[5:10]	DataFrame
  * Select rows by boolean vector	df[bool_vec]	DataFrame

* Elementwise NumPy ufuncs (log, exp, sqrt, …) and various other NumPy functions can be used with no issues on DataFrame, assuming the data within are numeric.
* On DataFrame .dot is matmul but on Series it is dot-product.

* Panel is a deprecated container of 3D data. Being transitioned to xarray package. Multi-index on DataFrame can achieve some of the same things.

* I/O functions.
* ML eco system: Statsmodels, sklearn-pandas, Featuretools, pandas-datareader, Quandl
* Cookbook: http://pandas.pydata.org/pandas-docs/stable/cookbook.html 
* For selection .loc offers a less-freetext interface than .query (but still only with run-time checking)
* With assignment of RHS to .loc the df is changed in place, without RHS a new Series is returned
* Use loc for label-oriented slicing and iloc positional slicing
* There are 2 explicit slicing methods, with a third general case
  * Positional-oriented (Python slicing style : exclusive of end)
  * Label-oriented (Non-Python slicing style : inclusive of end)
  * General (Either slicing style : depends on if the slice contains labels or positions)
* Ambiguity arises when an index consists of integers with a non-zero start or non-unit increment.
* New columns can (also) be created with applymap
* Multi-indexing is next level
* Grouping, groupby, get_group, lambda subf
* ...and more
