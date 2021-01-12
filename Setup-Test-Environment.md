* [Brief](#Brief)
* [Common commands](#common-commands)
* [Set environment variables](#Set-environment-variables)
* [Create virtual environment](#Create-virtual-environment)
* [Setup config for test](#Setup-config-for-test)
    * [db.json](#dbjson)
    * [django.json](#djangojson)
* [Run tests](#Run-tests)
* References
    * [Django Testing](https://docs.djangoproject.com/en/3.1/topics/testing/overview/)

# Brief
Test is critical to keep the project in high quality. This article record how I setup test environment in my dev machine.

<b>I created a test deployment and run all the test in that deployment.</b>

# setup
* You may want to read [How to setup Data Manager](How-to-setup-Data-Manager)

```bash
# my mordor config is located at ~/dm/deployment_configs/home
export MORDOR_CONFIG_DIR=~/dm/deployment_configs/home

# initialize the host for mordoor
mordor -a init-hosot -o trentor

# deploy the code
mordor -a stage -p dm -s test --update-venv

# run all tests
eae dm
python manage.py test -v=2
```


# Set environment variables
```bash
# DM_PROJECT_ROOT is where you checkout the git repo
export DM_PROJECT_ROOT=/mnt/DATA_DISK/projects/DataManager
export DM_DJANGO_TEST=1
```
You can put it in `~/.bashrc`

# Create virtual environment
```bash
mkdir ~/.venvs/dmtest
python3 -m venv ~/.venvs/dmtest
source ~/.venvs/dmtest/bin/activate
pip install pip setuptools --upgrade
pip install wheel
pip install -r ${DM_PROJECT_ROOT}/server/requirements.txt
```

# Setup config for test
```
mkdir -p ~/.dmtest/server
mkdir -p ~/.dmtest/server/logs
mkdir -p ~/.dmtest/server/configs
```

Create the following files in directory `~/.dmtest/server/configs`:

## **db.json**
```json
{
    "server":   "lab04.deepspace.local",
    "port":     60001,
    "username": "stonezhong",
    "password": "****",
    "db_name":  "test"
}
```
Note: I am using nginx to proxy the mysql, since mysql is in the docker swarm which my dev machine cannot access directly.

## **django.json**
```json
{
    "log_config": {
        "version": 1,
        "disable_existing_loggers": false,
        "formatters": {
            "standard": {
                "format": "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
            }
        },
        "handlers": {
            "fileHandler": {
                "class": "logging.handlers.TimedRotatingFileHandler",
                "level": "DEBUG",
                "formatter": "standard",
                "filename": "{{ log_dir }}/web.log",
                "interval": 1,
                "when": "midnight",
                "backupCount": 7
            }
        },
        "loggers": {
            "": {
                "handlers": ["fileHandler"],
                "level":    "DEBUG",
                "propagate": true
            },
            "django": {
                "handlers": ["fileHandler"],
                "level"   : "DEBUG",
                "propagate": true
            }
        }
    },
    "SECRET_KEY": "zoz#m&pm!t#0e4+%es_x!2n6(af6sh+@pt2gr03#n!=1%on*^g",
    "ALLOW_ANONYMOUS_READ": true,
    "airflow": {
        "base_url": "http://demo.dmbricks.com/airflow"
    }
}
```

# Run tests
```bash
source ~/.venvs/dmtest/bin/activate
cd $DM_PROJECT_ROOT/server
./test.sh
```