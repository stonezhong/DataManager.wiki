# Index
* Laverage catalog to load asset

# Laverage catalog to load asset

You should not load asset from physical path, such as
```
# Do not do this!
df = spark.read.parquet("hdfs://mycluster/foo/bar.parquet"
```