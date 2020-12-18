# Index
* [Setup environment variables](#Setup-environment-variables)
* [Install OS packages](#Install-OS-packages)
* [Install python virtual environments](#Install-python-virtual-environments)
* [config airflow](#config-airflow)
    * [Change airflow.cfg](#Change-airflowcfg)
* [Start and Stop](#Start-and-Stop)
* [Test the web access](#Test-the-web-access)
* [Create DAG folder](#Create-DAG-folder)
* [Setup Configs](#Setup-Configs)

# Setup environment variables
modify `~/.bashrc` and set:
```bash
export AIRFLOW_HOME=$HOME/airflow/home
```

# Install OS packages
```bash
sudo yum install mysql-devel
```

# Install python virtual environments
```bash
mkdir -p $AIRFLOW_HOME
mkdir -p ~/.venvs/airflow
python3 -m venv ~/.venvs/airflow
source ~/.venvs/airflow/bin/activate
pip install pip setuptools --upgrade
pip install wheel
pip install \
    apache-airflow[mysql]==1.10.12 \
    apache-airflow[password]==1.10.12 \
    --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-1.10.12/constraints-3.6.txt"
```

## Install some additional packages
```bash
pip install -r $ENV_HOME/apps/dm/current/airflow_requirements.txt
```

# config airflow
```bash
cd $AIRFLOW_HOME
source ~/.venvs/airflow/bin/activate
airflow        # it will fail but drop a airflow.cfg in $AIRFLOW_HOME
```

## Change airflow.cfg
```
sql_alchemy_conn = mysql://<MySQLUsername>:<MySQLPassword>@<MySQLHostName>:3306/<airflow_db_name>?charset=utf8mb4&binary_prefix=true
executor = LocalExecutor
load_examples = False
dags_are_paused_at_creation = False
min_file_process_interval = 30
dag_dir_list_interval = 30

[api]
auth_backend = airflow.api.auth.backend.default

[webserver]
rbac = True
```

## Initialize airflow db
Create db using SQL client: (I am using MySQL Workbench)
```
CREATE SCHEMA `<airflow_db_name>` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_bin ;
```

## Create first airflow user
```bash
# This create an admin user called mycat, with password foobar, change it to your own username and password
airflow create_user -r Admin -u mycat -e stonezhong@hotmail.com -f Stone -l Zhong -p foobar
```

```bash
source ~/.venvs/airflow/bin/activate
airflow initdb
```
# Start and Stop
```bash
source ~/.venvs/airflow/bin/activate
# start scheduler
airflow scheduler -D
# start web
airflow webserver -D -p 8080
```

# Test the web access
```bash
ssh -L 8080:localhost:8080 dmdemo
# then open a browser, access http://localhost:8080/ and see if it works, you will be prompted for username and password
```

# Create DAG folder
```bash
mkdir $AIRFLOW_HOME/dags
ln -s $ENV_HOME/apps/dm/current/airflow/daglib $AIRFLOW_HOME/dags/daglib
```

Also place a file `$AIRFLOW_HOME/dags/.airflowignore` with the following content:
```
^daglib/
```

# Setup Configs
We need the following config files in `$AIRFLOW_HOME/configs` directory.

```bash
# First, create the configs directory
mkdir $AIRFLOW_HOME/configs
```

## dc_config.json
* This file specify the Data Manager API endpoint, username and password. Below is an example
```json
{
    "url_base": "http://dmhost:8888/api",
    "username": "stonezhong",
    "password": "password"
}
```

## mysql.json
This file specify the mysql db for the DataManager. Below is an example:
```json
{
    "hostname": "mysql1",
    "username": "stonezhong",
    "password": "password",
    "db"      : "dm-beta",
    "charset" : "utf8"
}
```

## spark_etl.json
This file specify the deployer and job_submitter for the spark_etl. Below is an example:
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
                "run_dir": "hdfs:///etl/runs"
            }
        ]
    },
    "job_run_options": {
        "conf": {
            "spark.yarn.appMasterEnv.PYSPARK_PYTHON": "python3",
            "spark.executorEnv.PYSPARK_PYTHON": "python3"
        }
    }
}
```