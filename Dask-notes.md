* Designed to scale arrays (Numpy), data frames (Pandas), bags (generic Python objects/collections, PyToolz), and ML (sklearn) from from single thread/process/machine/small data to clusters and big data.
* Lazily constructs computation graphs that need to computed/persisted explicitly
* Has legacy thread and process executors, but recommends using the dask.distributed API for single-machine too.
* Can transport remote exception/call stack back to client machine.
* Can be extended by creating custom graphs, or using the delayed/future functions
* Can also create custom collections if dask.dataframe, dask.array, dask.bag are not sufficient
* Distributed scheduler has interactive ASCII progress bar and realtime updating dashboard with perf diagnostics
* Can be deployed on Kubernetes with Helm and on YARN too.
* Different from Spark in [many ways](http://docs.dask.org/en/latest/spark.html)
