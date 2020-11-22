* [dataset](#dataset)
* [asset](#asset)
* [data application](#data-application)
* [pipeline](#pipeline)

# dataset
The same as what [wiki's definition](https://en.wikipedia.org/wiki/Data_set), however, our dataset has extra attributes:
* major version and minor version. It will be easier to show some examples:
> asset1 and asset2 belongs to the same dataset, same major version and minor version, the should have exactly the same schema
> asset1 and asset2 belongs to the same dataset, same major version and different minor version, the asset with the higher minor version's schema should be backward compatible to the assert of a lower minor version
> asset1 and asset2 belongs to the same dataset, different major version, they could have totally unrelated, incompatible schemas.


# asset
Any asset belongs to a dataset. 

* asset is immutable. You cannot change the content of an asset.
* Within a dataset, asset is uniquely identified by path and revision
    * We usually uses <code>asset path</code> to represent an asset, for example, <code>tradings:1.0:1:/foo/bar</code> is an asset path, it represent an asset belongs to dataset <code>tradings</code>, where <code>major vesion</code> is 1.0 and <code>minor version</code> is 1, and the asset path is <code>/foo/bar.parquet</code>
* asset has revision. It allows user to fix an asset by re-publish it, when doing so, it automatically bumps the revision, and put the old asset in "deleted" status.

# Data Application
Data Application manipulates assets, it usually take zero or more assets as input and produces zero or more assets.

Data Application is usually located at [data-apps directory](https://github.com/stonezhong/DataManager/blob/master/data-apps/README.md), and
* You can use `etl.py` to build and deploy and run a Data Application
* Data Application is compatible cross all platforms, so you can easily migrate your data lake from one platform to other.

# Pipeline
A pipeline contains bunch of related tasks where the relationship can be expressed by a [DAG](https://en.wikipedia.org/wiki/Directed_acyclic_graph).

There are 3 types of tasks:
* Other: this type of task is simply invoking a data application
* SparkSQL: this type of task is simply run a sequence of SparkSQL statements, with the option of saving the query result to asset
* Dummy: this type of task is in a "glue" to stitch other tasks together.

A pipeline can declare "required" assets, so the system won't invoke a pipeline until the required assets are present in the system.
