# Brief
Test is critical to keep the project in high quality. This article record how I setup test environment in my dev machine.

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

# setup config for test
```
mkdir -p ~/.dmtest/server
mkdir -p ~/.dmtest/server/logs
mkdir -p ~/.dmtest/server/configs
```

Create the following files in directory `~/.dmtest/server/configs`:

**db.json**
```json
{
    "server":   "mysql-server-name",
    "username": "testuser",
    "password": "password",
    "db_name":  "testdb"
}
```
* `server`: you specify the mysql server. The test need a MySQL server to store temporary data
* `username`: mysql user's name
* `password`: mysql user's password
* `db_name`: just specify a database name