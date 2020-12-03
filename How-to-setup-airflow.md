# Setup environment variables
modify `~/.bashrc` and set:
```
export AIRFLOW_HOME=$HOME/airflow/home
```

# Install OS packages
```
sudo yum install mysql-devel
# You can use the alternative mariadb-devel as well
```

# Install python virtual environments
```
mkdir -p $AIRFLOW_HOME
mkdir -p ~/.venvs/airflow
python3 -m venv ~/.venvs/airflow
source ~/.venvs/airflow/bin/activate
pip install pip setuptools --upgrade
pip install wheel
```