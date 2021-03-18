# Indexes
* [Prepare](#prepare)
    * [Prepare dev machine](#prepare-dev-machine)
    * [Prepare target machine](#prepare-target-machine)
* [Deploy Data Manager and Data Application to target](#deploy-data-manager-and-data-application-to-target)
* [Build Data Applications](#build-data-applications)

# Prepare
## Prepare dev machine
I use Ubuntu 18.04 as my dev machine. Make sure you have python 3.6 (or above) and node 10.x installed.

checkout source code
```bash
mkdir ~/dm
cd ~/dm
git clone https://github.com/stonezhong/DataManager.git
```

create a directory `~/dm/.mordor`, in order to config mordor, you can reference some examples:
* [For local pyspack](https://github.com/stonezhong/DataManager/tree/master/mordor-config-examples/local-pyspark)
* [For oci DataFlow](https://github.com/stonezhong/DataManager/tree/master/mordor-config-examples/oci-dataflow)
* [For livy/HDFS](https://github.com/stonezhong/DataManager/tree/master/mordor-config-examples/livy)

```bash
mkdir ~/dm/.mordor

# modify ~/dm/.mordor/config.json, make sure it fits your environment
```

create a virtual environment
```bash
mkdir ~/dm/.venv
python3 -m venv ~/dm/.venv
source ~/dm/.venv/bin/activate
pip install pip setuptools --upgrade
pip install wheel mordor2 libsass
```

setup environment variable
```bash
# You can put it in ~/.bashrc
export MORDOR_CONFIG_DIR=~/dm/.mordor
```


## Prepare target machine

My target machine is CentOS 7. In this example, the target machine is `dmdemo2`

Install some necessary OS packages
```bash
yum install tmux mysql-devel graphviz
```

Optionally, if you want to use pyspark, you need to install JRE,
```bash
yum install java-1.8.0-openjdk

# on Oracle Linux 8, you can do
yum install jdk1.8
```

# Deploy Data Manager and Data Application to target

First, initialize target for mordor
```
source ~/dm/.venv/bin/activate
mordor -a init-host -o dmdemo2
```

Build and deploy
```
cd ~/dm/DataManager/server
pysassc explorer/templates/css/main.scss explorer/static/css/main.css
npm install # just need to do it once
npm run build-prod
mordor -a stage -p dm -s test --update-venv
mordor -a stage -p dmapps -s test --update-venv
```

Initialize
```
mordor -a run -p dm -s test -cmd="-a setup-airflow"
mordor -a run -p dm -s test -cmd="-a setup-dm"

# when you see "proxy? ", you can press enter if have direct INTERNET connection, or you can type a https proxy, e.g. http://www-proxy-hqdc.us.oracle.com:80
```

# Start
```bash
# login to the target

# To start datamanager web
eae dm
# In production environment, you can do below
python -m pip install gunicorn
gunicorn --workers=10 DataCatalog.wsgi -b 0.0.0.0:8888

# In beta environment, you can do
python manage.py runserver 0.0.0.0:8888

# To start datamanager scheduler
eae dm
./scheduler.py

# start airflow
source ~/airflow/.venv/bin/activate
airflow scheduler -D
airflow webserver -D -p 8080

# If you have firewall, you need to open port
sudo firewall-cmd --zone=public --permanent --add-port=8080/tcp
sudo firewall-cmd --zone=public --permanent --add-port=8888/tcp
sudo firewall-cmd --reload
```

# Build Data Applications
```bash
# on target
eae dmapps
./build.sh <app name>

# note, if you are using oci Data Flow, you need to 
1. add oci==2.26.0, oci-core=0.0.6 to data-apps virtual env
2. add oci-core and oci to all Data Application dependencies
3. add oci to airflow environment
```
