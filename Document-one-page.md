# Indexes
* [Concepts](#Concepts)
    * [Dataset](#Dataset)
        * [Dataset Path](#dataset-path)
    * [Asset](#Asset)
        * [Asset Path](#asset-path)
    * [Data Application](#Data-Application)
    * [Pipeline](#Pipeline)
    * [Execution](#Execution)
    * [Scheduler](#Scheduler)

# Concepts
## Dataset
<p>A dataset is a collection of asserts of the same schema.</p>

<p>
A dataset is uniquely identified by name, major version, and minor version. 
<ul>
    <li>You can bump the minor version if you change the schema which is compatible with the schema before the change</li>
    <li>You need to bump the major version if you change the schema which is <b>not compatible</b> with the schema before the change</li>
</ul>
</p>

Dataset attributes:
<table>
<tr>
    <th>Attribute</th>
    <th>Description</th>
</tr>
<tr>
    <td><b>name</b></td>
    <td>Name of the dataset.</td>
</tr>
<tr>
    <td><b>major version</b></td>
    <td>Major version of the dataset.</td>
</tr>
<tr>
    <td><b>minor version</b></td>
    <td>Minor version of the dataset, start from 1.</td>
</tr>
<tr>
    <td><b>author</b></td>
    <td>Person who owns the dataset, user should contact this person in case having any questions.</td>
</tr>
<tr>
    <td><b>description</b></td>
    <td>Document of the dataset, it helps user to understand the dataset, usually written by author.</td>
</tr>
<tr>
    <td><b>team</b></td>
    <td>Team who owns the dataset.</td>
</tr>
<tr>
    <td><b>Publish Time</b></td>
    <td>Time when the dataset was published.</td>
</tr>
<tr>
    <td><b>Expiration Time</b></td>
    <td>Time the dataset is expired. If missing, then it means the dataset is not expired.</td>
</tr>
</table>

### Dataset Path
It is a string that refers to a dataset. It's format is name:major_version:minor_version. For example, "tradings:1.0:1" refers to dataset whose name is tradings, major version is 1.0 and minor version is 1.

## Asset
<p>Asset carries data and can be loaded as dataframe in Apache Spark.</p>

<p>Asset belongs to dataset, and is uniquely identified by asset path within the dataset.</p>
<p>Asset can have many revisions. Given an asset, only the highest revision can be active, while others are deleted. Revision starts at 0 </p>

<p>An asset is a data object that can be loaded into dataframe in Apache Spark. For example, it can be a file in HDFS, or a object in AWS S3 buckets. It could be a parquet file, csv file, jsonl file, etc.</p>

Asset attributes:
<table>
<tr>
    <th>Attribute</th>
    <th>Description</th>
</tr>
<tr>
    <td><b>path</b></td>
    <td>Uniquely identify an asset within a dataset.</td>
</tr>
<tr>
    <td><b>Publish Time</b></td>
    <td>The time when the asset is published.</td>
</tr>
<tr>
    <td><b>Data Time</b></td>
    <td>The time the asset is for. If you re-compute the asset after you fix a data bug, the data time should not change.</td>
</tr>
<tr>
    <td><b>Row Count</b></td>
    <td>The row count for the dataframe loaded from this asset.</td>
</tr>
<tr>
    <td><b>Locations</b></td>
    <td>List of locations for the storage data for this asset. It is possible an asset has multiple locations, for example, one primary location and one backup location. dataframe loaded from different locations here should be exactly the same.</td>
</tr>
<tr>
    <td><b>Producer type</b></td>
    <td>
        <ul>
            <li>Spark-SQL  : The asset is produced by a Spark-SQL task, you can see all SQL steps that produces this asset</li>
            <li>Application: The asset is produced by an application task, you can see the argument passed to the app that produced this asset</li>
        </ul>
    </td>
</tr>
<tr>
    <td><b>Upstream</b></td>
    <td>List of asset paths that is involved in producing this asset.</td>
</tr>
<tr>
    <td><b>Downstream</b></td>
    <td>List of asset paths that this asset is involved during producing.</td>
</tr>
<tr>
    <td><b>Application</b></td>
    <td>Shows the name of the application that produced this asset.</td>
</tr>
<tr>
    <td><b>Arguments</b></td>
    <td>Shows the arguments the application used when producing this asset.</td>
</tr>
</table>

### Asset Path
It is a string that refers to an asset. 

Format 1: `dataset_name:major_version:minor_version:path`. For example, "tradings:1.0:1:/2020-10-20" refers to asset, belongs to dataset whose name is tradings, major version is 1.0, minor version is 1 and path of the asset is "/2020-10-20".

Format 2: `dataset_name:major_version:minor_version:path:revision`. For example, "tradings:1.0:1:/2020-10-20:0" refers to asset, belongs to dataset whose name is tradings, major version is 1.0, minor version is 1, path of the asset is "/2020-10-20" and revision is 0.

## Data Application
<p>A cross-platform Spark Application build on top of <a href="https://github.com/stonezhong/spark_etl">spark-etl</a></p>

* Data Application takes a JSON object as input
* Data Application returns a JSON object as output
* Data Application produces zero or more assets
* Data Application follows the [spark-etl](https://github.com/stonezhong/spark_etl) standard, you can use [etl.py](https://github.com/stonezhong/DataManager/blob/master/data-apps/etl.py) to build, deploy data applications.
    * Therefore, Data Application can run on various Apache Spark platforms (such as AWS EMR, in-premise Apache Spark, Databricks or even PySpark) without modification.
* A Data Application can be used for data ingestion. Some other systems call such application "Connector"

## Pipeline
<p>A Pipeline has collection of tasks, and the dependencies between tasks forms a <a href="https://en.wikipedia.org/wiki/Directed_acyclic_graph">DAG</a>.</p>

<p>
  <ul>
    <li>Spark-SQL task: The task executes bunch of SQL statements.</li>
    <li>Application task: The task executes a <a href="#Data Application">Data Application</a>.</li>
    <li>Dummy: Do nothing, usually acting as placeholder for flow control.</li>
  </ul>
</p>

## Execution
<p>Represent the execution of bunch of pipelines who has the same category, and the shared context</p>

<p>
When you create tasks for pipeline, either it is a Spark-SQL task or Application task, their arguments could be jinja template, and the task's argument is only materialize when it bound to an execution using it's context.
</p>

<p>
In the Execution page, you can see:
<ul>
    <li> airflow DAG for each pipeline</li>
    <li> airflow DAG run for each pipeline execution</li>
</ul>
</p>

Execution can be created in two way:
* Scheduler may create execution automatically
* You can manually create execution, for testing purpose or perhaps doing one-off job.

## Scheduler
<p>Represent an <a href="#Execution">execution</a> generator</p>

<p>
It generate execution at due time
</p>

Attributes:
<table>
<tr>
    <td><b>Name</b></td>
    <td>The name uniquely identifies a scheduler.</td>
</tr>
<tr>
    <td><b>Description</b></td>
    <td>The document that helps user to understand this scheduler.</td>
</tr>
<tr>
    <td><b>Paused</b></td>
    <td>If paused, the system won't create execution until it is unpaused.</td>
</tr>
<tr>
    <td><b>Catalog</b></td>
    <td>Specify the catalog for the execution generated.</td>
</tr>
<tr>
    <td><b>Context</b></td>
    <td>The context for the execution generated. It is a JSON string as jinja template, <code>due</code> is a <code>datetime</code> variable you can use as in the template</td>
</tr>
<tr>
    <td><b>Author</b></td>
    <td>The owner of the scheduler</td>
</tr>
<tr>
    <td><b>Interval</b></td>
    <td>Specify the frequency of the scheduler. You need to specify interval and unit.</td>
</tr>
<tr>
    <td><b>Start</b></td>
    <td>The first due for the scheduler.</td>
</tr>
<tr>
    <td><b>End</b></td>
    <td>The due must before "End" time, if End is missing, then the restriction for due is removed.</td>
</tr>
</table>
