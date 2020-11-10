# Index
* [Laverage data catalog to load asset](#Laverage-data-catalog-to-load-asset)


# Laverage data catalog to load asset

You should not load asset from physical path, such as code below. This make your pipeline deeply coupled with the physical storage location and layouer.
```
# Do not do this!
df = spark.read.parquet("hdfs://mycluster/foo/bar.parquet")
```
Instead, you should do things like below, you have benefits like:
* If you decide to change the data location, your pipeline stay unbroken
* You can have a test environment where the actual data points to mock data, so you can test your pipeline with small scale of data.
```
df = catalog_client.load_asset("daily_trading:1.0:0:/2020-11-05")
```
