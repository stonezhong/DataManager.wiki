# Create pipeline `import-trading-data`

## Step 1: login, and click Pipelines menu, then click "Create" button

In "Basic Info" tab:
* set name to `import-trading-data`
* set team to `trading`
* set category to `daily-trading`
* set type to `simple-flow`

In "Tasks" tab:
* Create task `begin`
    * name is `begin`
    * type is `Dummy`
* create task `import-trading-data-nasdaq`
    * name is `import-trading-data-nasdaq`
    * type is `Application`
    * Select "Import Trading Data" application
    * set arguments to `{"action": "import-data", "market": "NASDAQ", "data_root":"hdfs:///data"}`

