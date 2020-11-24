* Change `server/build-js.sh`, from 
```
#!/bin/sh

npm run build-prod
```

to 
```
#!/bin/sh

npm run build-dev
```

* Change `server/explorer/processors.py`, change to 
```
def environment(request):
    return {
        "ENV_is_production": False
    }
```

* To debug reactjs, also need to install `React Developer Tools`
