* [Typical Lakehouse and Data Manager](#typical-lakehouse-and-data-manager)
* [Data Manager Features](#data-manager-features)
    * [Data Catalog: a data marketplace](#data-catalog-a-data-marketplace)
* [Why you need to use Data Manager](#why-you-need-to-use-data-manager)
* [Typical Data Lake Problems](#)
* [Glossary](#glossary)

# Typical Lakehouse and Data Manager
<img src="https://data-manager-docs.s3-us-west-2.amazonaws.com/wiki-diagrams/lakehouse.png" />


# Data Manager Features
## Data Catalog: A data marketplace
Data Manager provides data catalog, which makes Data Manager a marketplace that connects data publishers and data consumers, where data publishers can publish datasets, assets and data consumers can find datasets they are interested, and explore datasets and assets. Here are detailed features:
* For data publisher, it has a set of REST APIs that:
    * data publisher can publish dataset, set description, schema, sample data, schema description per column, primary key, uniqe key, foreign key.
    * dataset publisher can set constraints. (constraints helps others to understand the data)
    * publisher can maintain schema evolution by using major version, minor version
        * bump major version when breaking change made to schema
        * bump minor version when non-breaking change made to schema
        * data publisher should notify data consumer about the schema change ahead, and produce asset for both old schema and new schema for a period of time to allow data consumer to update their pipeline.
* For data consumers, it allows them to:
    * a set of REST APIs that allow data consumer to find physical location from the abstract asset path. (same as RDBMS, when using RDBMS, you do not need to remember which file stores a table, you just deal with tables)
    * data consumer can browse all datasets.
    * data consumer can search datasets by schema information. For example, find all dataset that has a column.
    * data consumer can search datasets by glossary. If the dataset is associated with glossary, it will show up in the search result. (this is because publisher can refer to glossary when describe a dataset or a column)
    * data consumer can view dataset schema and sample data. -- This also helps data consumer to understand data
    * data consumer can view dataset metadata, such as publisher, description, etc. So data consumer can contact data publisher for any questions.

## A Data Pipeline Engine with self-serviceable Web UI


# Why you need to use Data Manager
If you are bothered by any of the following problems, you should consider try Data Manager since it has solved those problems for you.

# Typical Lakehouse Problems
<table>
    <tr>
        <th>Symptom</th>
        <th>Category</th>
        <th>Solution</th>
    </tr>
    <tr>
        <td>Our data lake has too many assets, I have a hard time to find the asset I need.</td>
        <td>Data Catalog</td>
        <td>Data Manager provides a Data Catalog, through it, you can 
            <ul>
                <li>Browse all datasets with metadata, such as author, team, when it is published, schema, snippet, versions</li>
                <li>Browse all assets for a given dataset</li>
            </ul>
            Please checkout an example <a href="https://prod.dmbricks.com/explorer/datasets">her</a>
        </td>
    </tr>
    <tr>
        <td>Our data team has 5 data engineers, 10 data scientists and analysts, and around 100 business users. User constantly need to build new ETL pipeline to add or enhance fact table, dimension table. However, all the request goes to those 5 data engineers since they need to write python code to build ETL pipeline and deploy the code to airflow, so data engineer becomes the bottleneck.</td>
        <td>Automation of ETL pipeline</td>
        <td>Data Manager allows user to build ETL pipeline using SQL statement, creation, deployment and schedule of the pipeline can be done via UI. <a href="https://prod.dmbricks.com/explorer/pipelines">Here</a> is an example</td>
    </tr>
    <tr>
        <td>Our datalake uses AWS EMR and stores all assets in AWS S3, now we want to move the datalake to Google Cloud Platform and we need to change lots of code</td>
        <td>abstract-layer-for-asset-path, abstract-layer-for-spark-access</td>
        <td>First, when you use RDBMS, how often do you need to worry about where in file system a table is stored? No. Data Manager has adopt the best practice from RDBMS, when you build pipeline, you refer to "logical asset name" instead of physical location of the asset, Data Manager's Data Catalog maintain the mapping. So if you move your data lake from one location to other location, you can keep the logical asset name unchanged while change the physical location of the assets, all your investment in SQL statement in your pipeline will be protected and not broken.<br /><br />
        Second, with python package spark-etl, your code for build, deploy and launch spark job is build on top an abstract layer which fits most major public provider for apache Spark, such as AWS EMR, Oracle OCI DataFlow, etc. So when you want to move your data lake form one platform to another platform, the migration cost is very low.
        </td>
    </tr>
    <tr>
        <td>In many cases, even the dataset has description, I am still having hard time to understand it, for example, I do not know how the dataset is being produced</td>
        <td>data-linage</td>
        <td>Data Catalog provides data linage information at asset level. When you view an asset, you will see followings:
            <ul>
                <li>List of other assets being uses when producing this asset</li>
                <li>The application of SQL statement that produces this asset</li>
                <li>List of other assets that is produced from this asset</li>
            </ul>
            <a href="https://prod.dmbricks.com/explorer/datasets">Here</a> is an example.
        </td>
    </tr>
</table>

# Glossary
## Dataset
## Asset
## Data Publisher
## Data Consumer
## Data Application
## Data Pipeline
