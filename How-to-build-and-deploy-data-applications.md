* [Step 1: config ssh on devbox](#Step-1-config-ssh-on-devbox)
* [Step 2: checkout DataManager from github](#Step-2-checkout-DataManager-from-github)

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