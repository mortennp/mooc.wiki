* Designed to scale arrays (Numpy), data frames (Pandas), collections (PyToolz), and ML (sklearn) from from single thread/process/machine/small data to clusters and big data.
* Lazily constructs computation graphs that need to computed/persisted explicitly
* Has legacy thread and process executors, but recommends using the dask.distributed API for single-machine too.
* Can transport remote exception/call stack back to client machine.
