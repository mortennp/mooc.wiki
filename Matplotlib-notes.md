* Pyplot mimicks Matlab.
* Indexing is (row, column) or (width, height)
* Properties set by args, property set on return obj, or setp
* Setp is vectorized
* Subplot(211) = subplot(2, 1, 1) – rowno, colno, plotno in arange(numcols * numrows)
* Two calls on same subplot/axes draw to graphs in same
* Annotate to put callouts in figure
* Imshow can interpolate
* A lot of the plotting functions, hist for example, returns objects for further use in plotting
* Path plot can illustrate curves and control points
* Streamplot/quiver is for vector fields
* Simple 3D is possible too
* Can add table to an x-axis: https://matplotlib.org/gallery/misc/table_demo.html 
* Has simple widgets with event hooks!
* Fill can be used for curves and polygons
* Date major and minor ticks with custom formatters for time series data
* Log axis for data across orders of magnitude
* Polar plots
* TeX and LaTex formatting of text – using (semi-limited) internal engine or full external TeX engine
* Xkcd-style plots
* Figure contain Axes that represent at plot, do not confuse with axis.
* Formatters are lambdas to transform typically a number into a nice string
* Can save to disk in many different formats
* rcParams and styles, including Seaborn
