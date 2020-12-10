# Indexes
* [Concepts](#Concepts)
    * [Dataset](#Dataset)
    * [Asset](#Asset)
    * [Data Application](#Data-Application)
    * [Pipeline](#Pipeline)
    * [Execution](#Execution)
    * [Scheduler](#Scheduler)

# Concepts
## Dataset
<p>A dataset is a collection asserts of the same schema.</p>

<p>
A dataset is uniquely identified by name, major version, and minor version. If name is the same, if major version is different, then the schema could be totally incompatible. If only minor version is different, then the schema of dataset with higher minor version should be backward compatible with the schema of dataset with lower minor version.
</p>

Other attributes:
<table>
<tr>
    <td><b>author</b></td>
    <td>The person who owns the dataset, user should contact this person in case having any questions.</td>
</tr>
<tr>
    <td><b>description</b></td>
    <td>Document of the dataset, user should read description first in case having any questions.</td>
</tr>
<tr>
    <td><b>team</b></td>
    <td>The team who owns the dataset.</td>
</tr>
<tr>
    <td><b>Publish Time</b></td>
    <td>The time when the dataset was published.</td>
</tr>
<tr>
    <td><b>Expiration Time</b></td>
    <td>The time the dataset is expired. If missing, then it means the dataset is not expired.</td>
</tr>
</table>

### dataset path
dataset path is a string that refers to a dataset. It's format is name:major_version:minor_version. For example, "tradings:1.0:1" refers to dataset whose name is tradings, major version is 1.0 and minor version is 1.

## Asset
<p>An asset carries data and can be loaded as dataframe in Apache Spark.</p>

<p>
Asset belongs to dataset, and is uniquely identified by path with the dataset. 
</p>

### dataset path
asset path is a string that refers to an asset. 

Format 1: name:major_version:minor_version:path. For example, "tradings:1.0:1:/2020-10-20" refers to asset, belongs to dataset whose name is tradings, major version is 1.0, minor version is 1 and path of the asset is "/2020-10-20".

Format 2: name:major_version:minor_version:path:revision. For example, "tradings:1.0:1:/2020-10-20:0" refers to asset, belongs to dataset whose name is tradings, major version is 1.0, minor version is 1, path of the asset is "/2020-10-20" and revision is 0.

## Data Application
## Pipeline
## Execution
## Scheduler

