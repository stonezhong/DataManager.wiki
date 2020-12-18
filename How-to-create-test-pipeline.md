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
* create task `import-trading-data-nyse`
    * name is `import-trading-data-nyse`
    * type is `Application`
    * Select "Import Trading Data" application
    * set arguments to `{"action": "import-data", "market": "NYSE", "data_root":"hdfs:///data"}`
* create task `create-view`
    * name is `create-view`
    * type is `Application`
    * Select "Import Trading Data" application
    * set arguments to below
```
{
    "action": "create-view", 
    "loader": {
        "name": "union",
        "args": {
            "dsi_paths": [
                "{{xcom['import-trading-data-nasdaq'].dsi_path}}",
                "{{xcom['import-trading-data-nyse'].dsi_path}}"
            ]
        }
    }
}
```
* Create task `end`
    * name is `end`
    * type is `Dummy`

Set dependency, so we have
```
begin --> import-trading-data-nasdaq
begin --> import-trading-data-nyse
import-trading-data-nyse --> create-view
import-trading-data-nyse --> create-view
create-view --> end
```

# Step 3
Test pipeline "import-trading-data"

* Step 1: click menu "Executions"
* Step 2: click "Create"
* Step 3: set name to `test-import-trading-data`
* Step 4: set Category to `daily-trading`
* Step 5: set context to `{"dt": "2020-12-15"}`
* Step 6: unpause the "import-trading-data" pipeline
* Step 7: attach the "import-trading-data" pipeline

