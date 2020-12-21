# Brief
Test is critical to keep the project in high quality. This article record how I setup test environment in my dev machine.

# Create virtual environment
```bash
# assuming DM_PROJECT_ROOT is where you checkout the git repo
mkdir ~/.venvs/dmtest
python3 -m venv ~/.venvs/dmtest
source ~/.venvs/dmtest/bin/activate
pip install pip setuptools --upgrade
pip install wheel
pip install -r ${DM_PROJECT_ROOT}/server/requirements.txt
```

# setup config for test
```
mkdir -p ~/.dmtest/server
# copy mordor config to this directory
cp ~/.mordor/configs/dm/prod/* ~/.dmtest/server
```
