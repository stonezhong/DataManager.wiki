	* [Brief](#brief)
* [The sample Data Application](#the-sample-data-application)
	* [Build and deploy](#build-and-deploy)
	* [Register with Data Manager](#register-with-data-manager)
* [Create a pipeline](#create-a-pipeline)
* [Create a scheduler](#create-a-scheduler)
* [Unpause the pipeline](#unpause-the-pipeline)

# Brief
This article discuss how to use Data Manager UI after you have installed it.

# The sample Data Application
## Build and deploy
You need to ssh to the dm server, to build the application, you need to do
```
ssh <your-host>
eae dmapps
./build.sh generate_trading_samples
```

## Register with Data Manager
The purpose of this step is to let Data Manager know you have this data application. To do this, you need to login to Data Manager, then
* Click menu "Application", then click button "Create"
* set name to `Import Trading Data`
* set team to `trading`
* set description to `Application to generate Trading Samples`
* set Location to `hdfs:///beta/etl/apps/generate_trading_samples/1.0.0.0`

# Create a pipeline
Now, let's create a pipeline to ingest the trading sample data. 

<ul>
    <li>Click the menu "Pipelines", then click button "Create"</li>
    <li>In "Basic Info" tab
        <ul>
            <li>set name to <code>import-trading-data</code></li>
            <li>set team to <code>trading</code></li>
            <li>set category to <code>daily-trading</code></li>
            <li>set type to <code>simple-flow</code></li>
        </ul>
    </li>
    <li>In "Tasks" tab:
        <ul>
            <li>Create task <code>begin</code> -- click the button "Add Task"
                <ul>
                    <li>name is <code>begin</code></li>
                    <li>type is <code>Dummy</code></li>
                </ul>
            </li>
            <li>create task <code>import-trading-data-nasdaq</code>
                <ul>
                    <li>name is <code>import-trading-data-nasdaq</code></li>
                    <li>type is <code>Application</code></li>
                    <li>Select "Import Trading Data" application</li>
                    <li>set arguments to 
                    <pre>
{
    "action": "import-data", 
    "market": "NASDAQ", 
    "base_location":"/", 
    "repo":"main",
    "dt": "{{dt}}"
}
</pre>
                    </li>
                </ul>
            </li>
            <li>create task <code>import-trading-data-nyse</code>
                <ul>
                    <li>name is <code>import-trading-data-nyse</code></li>
                    <li>type is <code>Application</code></li>
                    <li>Select "Import Trading Data" application</li>
                    <li>set arguments to 
                    <pre>
{
    "action": "import-data", 
    "market": "NYSE", 
    "base_location":"/", 
    "repo":"main",
    "dt": "{{dt}}"
}
</pre>
                    </li>
                </ul>
            </li>

            <li>create task <code>create-view</code>
                <ul>
                    <li>name is <code>create-view</code></li>
                    <li>type is <code>Application</code></li>
                    <li>Select "Import Trading Data" application</li>
                    <li>set arguments to below
<pre>
```json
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
</pre>
                    </li>
                </ul>
            </li>
        </ul>
    </li>
</ul>

* In "Tasks" tab:
	* Create task `begin` -- click the button "Add Task"
		* name is `begin`
		* type is `Dummy`
	* create task `import-trading-data-nasdaq`
		* name is `import-trading-data-nasdaq`
		* type is `Application`
		* Select "Import Trading Data" application
		* set arguments to `{"action": "import-data", "market": "NASDAQ", "data_root":"hdfs:///beta/data/tradings"}`
	* create task `import-trading-data-nyse`
		* name is `import-trading-data-nyse`
		* type is `Application`
		* Select "Import Trading Data" application
		* set arguments to `{"action": "import-data", "market": "NYSE", "data_root":"hdfs:///beta/data/tradings"}`
	* create task `create-view`
		* name is `create-view`
		* type is `Application`
		* Select "Import Trading Data" application
		* set arguments to below
```json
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

* Set dependency, so we have
```
begin --> import-trading-data-nasdaq
begin --> import-trading-data-nyse
import-trading-data-nyse --> create-view
import-trading-data-nyse --> create-view
create-view --> end
```

After pipeline is created, you can refresh the page to see the airflow DAG link.

# Create a scheduler
Now, we need to create a scheduler so we can run this pipeline regularly. Click the button "Schedulers", then click the button "Create"
* set name to `daily-trading`
* set description to `daily trading scheduler`
* set category to `daily-trading`
* set context to `{"dt": "{{due.strftime(‘%Y-%m-%d’)}}"}`
* set team to `trading`
* set Interval to `1 DAY`
* set Start to `2021-03-08 00:00:00` for example
then click button "Save changes"

# Unpause the pipeline
Since the pipeline is in "paused" status after it has been created. Let's unpause it.

Click the menu "Pipelines", then click "import-trading-data" and click the button "unpause"
