# Ideas

## Writers

Currently, `coreutils` doesn't have anything built-in for writing to files.  Given that everything in `coreutils` is an iterator, it isn't difficult to use a for-loop to read from a chain and write out the 
records.  And frequently there are some details that need to be implemented along with the logic that writes
out records.  But that said, convenient writers that can be chained, just like `head()` and `show()`, are
desirable and completely consistent with `coreutils` philosophy of making most ETL tasks simple and hard
tasks possible.

## Memory Joins

Often times a faster form of joining takes the shape of a "lookup" where one dataset is dramatically smaller than the other set.  In this case, the smaller set is turned into a map (dictionary) based on a desirable key and cached in memory.  Then the larger dataset is passed through, looking up into the cached dictionary the desired key and augmenting the record with values obtained from the lookup.  It avoids a sort on the larger dataset, which can provide substantial efficiency gains.

## Data Profiling

Using straightforward data analysis techniques, characteristics about a dataset can be determined.  These include:

* data type
* cardinality
* min, max, mode, median and average values
* pattern identification
* frequency distributions

## Sampling

For truly enormous datasets, we often need to work with a subset of records, so these components would assist with that.

* cull every nth record
* random percentage of the dataset
* random number of records

## More Visualizations

* columnar output in various ways

## Use the `csv` package to read CSV files

* it provides far better parsing than the very simplistic approach currently used

## Network Resources

* implement a reader based on `urllib`
* ssh reader
* ftp reader
* connect to a host and port

The last type of socket-based reader probably comes with read blocking problems, so it definitely will be 
one of the more challenging implementations.
