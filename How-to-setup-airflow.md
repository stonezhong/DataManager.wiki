modify `~/.bashrc` and set:
```
export AIRFLOW_HOME=$HOME/airflow/home
```

```
mkdir -p $AIRFLOW_HOME
mkdir -p ~/.venvs/airflow
python3 -m venv ~/.venvs/airflow
source ~/.venvs/airflow/bin/activate
pip install pip setuptools --upgrade
pip install wheel
```