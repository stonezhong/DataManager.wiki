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
A dataset is uniquely identified by name, major version, and minor version. If name is the same, if major version is different, then the schema could be totally incompatible. If name is the same, if only minor version is different, then the schema of dataset with higher minor version should be backward compatible with the schema of dataset with lower minor version.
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

## Asset
## Data Application
## Pipeline
## Execution
## Scheduler

