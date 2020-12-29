* [Step 1: deploy data-apps to target using mordor](#Step-1-deploy-data-apps-to-target-using-mordor)
* [Step 2: checkout DataManager from github](#Step-2-checkout-DataManager-from-github)
* [Step 3: Create a virtual environment on devbox](#Step-3-Create-a-virtual-environment-on-devbox)
* [Step 4: config](#Step-4-config)
* [Step 5: build and deploy](#Step-5-build-and-deploy)

# Step 1: deploy data-apps to target using mordor
Here is my mordor application config:
```json
        "dmapps_beta": {
            "stage"       : "beta",
            "name"        : "dmapps",
            "home_dir"    : "/home/stonezhong/DATA_DISK/projects/DataManager/data-apps",
            "deploy_to"   : [ "dmhost" ],
            "use_python3" : true,
            "config"      : {
                "config.json": "copy"
            }
        },
```
Here is how the config.json looks like:
```json
{
    "deployer": {
        "class": "spark_etl.deployers.HDFSDeployer",
            "args": [
                {
                    "bridge": "spnode1",
                    "stage_dir": "/root/.stage"
                }
            ]
        },
    "job_submitter": {
        "class": "spark_etl.job_submitters.livy_job_submitter.LivyJobSubmitter",
        "args": [
            {
                "service_url": "http://10.0.0.18:60008/",
                "username": "root",
                "password": "changeme",
                "bridge": "spnode1",
                "stage_dir": "/root/.stage",
                "run_dir": "hdfs:///beta/etl/runs"
            }
        ]
    },
    "job_run_options": {
        "conf": {
            "spark.yarn.appMasterEnv.PYSPARK_PYTHON": "python3",
            "spark.executorEnv.PYSPARK_PYTHON": "python3"
        }
    },
    "deploy_base": "hdfs:///beta/etl/apps"
}

```

Once you have mordor setup, you can run command below to deploy it
```bash
mordor -a stage -p dmapps --stage beta --update-venv T
```

# Step 1: config ssh on devbox
Apache Spark setup is normal. You need to pick one spark node to act as "bridge", you need to config your `~/.ssh/config` to make sure you can ssh to the `bridge` without password from your devbox.

# Step 2: checkout DataManager from github

```
git clone https://github.com/stonezhong/DataManager.git
```

# Step 3: Create a virtual environment on devbox
```
mkdir -p ~/.venvs/build-data-apps
python3 -m venv ~/.venvs/build-data-apps
source ~/.venvs/build-data-apps/bin/activate
pip install pip setuptools --upgrade
pip install wheel
pip install spark-etl
```

# Step 4: config
Create a configuration file at data-apps/config.json, here is what I have as an example:
```
{
    "deployer": {
        "class": "spark_etl.deployers.HDFSDeployer",
        "args": [
            {
                "bridge": "spnode1",
                "stage_dir": "/root/.stage"
            }
        ]
    },
    "job_submitter": {
        "class": "spark_etl.job_submitters.livy_job_submitter.LivyJobSubmitter",
        "args": [
            {
                "service_url": "http://10.0.0.18:60008/",
                "username": "root",
                "password": "changeme",
                "bridge": "spnode1",
                "stage_dir": "/root/.stage",
                "run_dir": "hdfs:///etl-prod/runs"
            }
        ]
    },
    "job_run_options": {
        "conf": {
            "spark.yarn.appMasterEnv.PYSPARK_PYTHON": "python3",
            "spark.executorEnv.PYSPARK_PYTHON": "python3"
        }
    },
    "deploy_base": "hdfs:///etl-prod/apps"
}
```

Note, you need to create those HDFS directory manually, you can do it in the `bridge` machine:
```
ssh spnode1
hdfs dfs -mkdir /etl-prod
hdfs dfs -mkdir /etl-prod/apps
hdfs dfs -mkdir /etl-prod/runs
```

* I have a livy username `root` with password `changeme`
* nginx is proxying livy at port 60008 (on host 10.0.0.18)

# Step 5: build and deploy
```
cd data-apps
source ~/.venvs/build-data-apps/bin/activate
./build_all.sh
```
After you finish the deployment, ssh to bridge to verify it:
```bash
[root@spnode1 ~]# hdfs dfs -ls /etl-prod/apps
Found 4 items
drwxr-xr-x   - root supergroup          0 2020-12-18 07:45 /etl-prod/apps/dummy
drwxr-xr-x   - root supergroup          0 2020-12-18 07:45 /etl-prod/apps/execute_sql
drwxr-xr-x   - root supergroup          0 2020-12-18 07:46 /etl-prod/apps/generate_trading_samples
drwxr-xr-x   - root supergroup          0 2020-12-18 07:46 /etl-prod/apps/get_schema
```