# Indexes
* [Step 1: Prepare](#step-1-prepare)
    * [Prepare dev machine](#prepare-dev-machine)
    * [Prepare target machine](#prepare-target-machine)
* [Build and Deploy Data Applications](#build-and-deploy-data-applications)

# Step 1: Prepare
## Prepare dev machine
I use Ubuntu 18.04 as my dev machine. Make sure you have python 3.6 (or above) and node 10.x installed.

checkout source code
```bash
mkdir ~/dm
cd ~/dm
git clone https://github.com/stonezhong/DataManager.git
```

create a directory `~/dm/.mordor`, copy content from xyz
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

My target machine is CentOS 7.

Install some necessary OS packages
```bash
yum install tmux mysql-devel graphviz
```

Optionally, if you want to use pyspark, you need to install JRE,
```bash
yum install java-1.8.0-openjdk
`



# Build and Deploy Data Applications
<details>
<summary>Build and Deploy Data Applications</summary>

```bash
# You need to ssh to the target machine
eae dmapps
./build.sh <application_name>

# here is an example:
./build.sh execute_sql
```



</details>

# Register Data Applications

You need to register system data application, and your user defined data applications. You can go to he "Applications" menu and do it.

Here is an example:
![alt text](https://data-manager-docs.s3-us-west-2.amazonaws.com/register-apps.png "Create Application")

