# TODO: merge this document into [User Document](Document one page)

* [dataset](#dataset)
* [asset](#asset)
* [data application](#data-application)
* [pipeline](#pipeline)
* [Schedule](#schedule)
* [Execution](#execution)

# dataset
The same as what [wiki's definition](https://en.wikipedia.org/wiki/Data_set), however, our dataset has extra attributes:
* major version and minor version. It will be easier to show some examples:
> asset1 and asset2 belongs to the same dataset, same major version and minor version, the should have exactly the same schema

> asset1 and asset2 belongs to the same dataset, same major version and different minor version, the asset with the higher minor version's schema should be backward compatible to the assert of a lower minor version

> asset1 and asset2 belongs to the same dataset, different major version, they could have totally unrelated, incompatible schemas.


# asset
Any asset belongs to a dataset. 

* asset has `revision` field.
* asset is immutable. The data content of an asset for a given revision is not suppose to change.
* Within a dataset, asset is uniquely identified by path and revision
    * We usually uses <code>asset path</code> to represent an asset, for example, <code>tradings:1.0:1:/foo/bar</code> is an asset path, it represent an asset belongs to dataset <code>tradings</code>, where <code>major vesion</code> is 1.0 and <code>minor version</code> is 1, and the asset path is <code>/foo/bar.parquet</code>
* asset has revision. It allows user to fix an asset by re-publish it, when doing so, it automatically bumps the revision, and put the old asset in "deleted" status.
* for all asset belongs to the same dataset, same path, only 1 revision is active, all other revisions should be marked as "deleted" status

About delete asset
* `DELETE` an asset is just put an `deleted_time` field in the asset. This way, we never publish the same asset, same revision more than once.
* When you `DELETE` an asset, Data Manager does not delete the underlying data in storage.

# Data Application
Data Application manipulates assets, it usually take zero or more assets as input and produces zero or more assets.

Data Application is usually located at [data-apps directory](https://github.com/stonezhong/DataManager/blob/master/data-apps/README.md), and
* You can use `etl.py` to build and deploy and run a Data Application
* Data Application is compatible cross all platforms, so you can easily migrate your data lake from one platform to other.

You can register a data application after you have it deployed. Once a data application is registered to Data Manager, you can use the Data Application when building the ETL pipeline.

# Pipeline
A pipeline contains bunch of related tasks where the relationship can be expressed by a [DAG](https://en.wikipedia.org/wiki/Directed_acyclic_graph).

There are 3 types of tasks:
* Other: this type of task is simply invoking a data application
* SparkSQL: this type of task is simply run a sequence of SparkSQL statements, with the option of saving the query result to asset
* Dummy: this type of task is in a "glue" to stitch other tasks together.

A pipeline can declare "required" assets, so the system won't invoke a pipeline until the required assets are present in the system.

Data Manager leverage Airflow to manages the pipeline, it creates an airflow DAG for any pipeline you defined, and let airflow to manage the runtime status of a pipeline.

# Schedule
You create schedule, the schedule support various frequency, such as daily, hourly, monthly, etc.

Once a schedule is due, it will create an "execution", the "execution" will invoke all the pipeline which is interested in the category of the schedule.

# Execution
When a schedule is due, it will create a "execution". The execution will trigger all pipeline that is interested in schedule (by matching the category).

Here are some rules:
* it will only invoke pipeline that is not "paused"
* if all the pipeline invoked are done, the "execution" is marked as "finished"
