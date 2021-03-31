* [Brief](#brief)
* [The sample Data Application](#the-sample-data-application)
	* [Build and deploy](#build-and-deploy)
	* [Register with Data Manager](#register-with-data-manager)
* [Create a Data Repository](#create-a-data-repo)
* [Create a pipeline](#create-a-pipeline)
* [Create a scheduler](#create-a-scheduler)
* [Unpause the pipeline](#unpause-the-pipeline)
* [Create a SQL pipeline](#create-a-sql-pipeline)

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

# Create a data repo
<ul>
    <li>Click the menu "Data Repositories"</li>
    <li>set name to <code>main</code></li>
    <li>set type to <code>Hadoop File System</code></li>
    <li>set details to
        <pre>
{
  "base_url": "hdfs:///beta/data"
}
        </pre>
    </li>
</ul>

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
{
    "action": "create-view", 
    "dt": "{{dt}}",
    "repo": "main",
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
</pre>
                    </li>
                </ul>
            </li>
        </ul>
    </li>
    <li>Create task <code>end</code>
        <ul>
            <li>name is <code>end</code></li>
            <li>type is <code>Dummy</code></li>
        </ul>
    </li>
    <li>Set dependency, so we have
<pre>
begin --> import-trading-data-nasdaq
begin --> import-trading-data-nyse
import-trading-data-nyse --> create-view
import-trading-data-nyse --> create-view
create-view --> end
</pre>
    </li>
</ul>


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

# Create a SQL pipeline

Now, let's create another pipeline to do some data transformation using SQL statement.

<ul>
    <li>First, click the menu "Pipelines", then click button "create"</li>
    <li>In "Basic Info" tab
        <ul>
            <li>set name to <code>get-top-picks</code></li>
            <li>set team to <code>trading</code></li>
            <li>set category to <code>daily-trading</code></li>
            <li>set type to <code>simple-flow</code></li>
            <li>set "Required assets" to <code>tradings:1.0:1:/{{dt}}</code></li>
        </ul>
    </li>
    <li>In "Tasks" tab:
        <ul>
            <li>Create task <code>get-top-pick</code> -- click the button "Add Task"
                <ul>
                    <li>type is <code>Spark-SQL</code></li>
                    <li>Click button "Add Step" in tab Spark-SQL
                        <ul>
                            <li>set name to <code>get-top-picks</code></li>
                            <li>import asset <code>tradings:1.0:1:/{{dt}}</code> as <code>tradings</code></li>
                            <li>set SQL statement to below
<pre>
SELECT 
    symbol, sum(amount) as volume
FROM tradings
GROUP BY symbol
ORDER BY sum(amount)
LIMIT 3
</pre>
                            </li>
                            <li>check "Write Output"</li>
                            <li>set Location to <code>hdfs:///beta/data/top_picks/{{dt}}.parquet</code></li>
                            <li>set Asset Path to <code>top_picks:1.0:1:/{{dt}}</code></li>
                            <li>set datatime to <code>{{dt}} 00:00:00</code></li>
                            <li>set type to <code>parquet</code></li>
                            <li>set Write Mode to <code>overwrite</code></li>
                        </ul>
                    </li>
                </ul>
            </li>
        </ul>
    </li>
</ul>


