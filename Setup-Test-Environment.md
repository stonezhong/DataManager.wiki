# Brief
Test is critical to keep the project in high quality. This article record how I setup test environment in my dev machine.

# Create virtual environment
```bash
mkdir ~/.venvs/dmtest
python3 -m venv ~/.venvs/dmtest
source ~/.venvs/dmtest/bin/activate
pip install pip setuptools --upgrade
pip install wheel
pip install -r requirements.txt
```

