* [Brief](#Brief)
* [Setup](#setup)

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

# Setup
* You may want to read [How to setup Data Manager](How-to-setup-Data-Manager)

```bash
# my mordor config is located at ~/dm/deployment_configs/home
export MORDOR_CONFIG_DIR=~/dm/deployment_configs/home

# initialize the host for mordoor
mordor -a init-hosot -o trentor

# deploy the code
mordor -a stage -p dm -s test --update-venv
```

# Run tests
```bash
# run all tests
eae dm
python manage.py test -v=2
```