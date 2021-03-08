* [Brief](#brief)
* [The sample Data Application](#the-sample-data-application)
	* [Build and deploy](#build-and-deploy)
	* [Register with Data Manager](#register-with-data-manager)


# Brief
This article discuss how to use Data Manager UI after you have installed it.

# The sample Data Application
## Build and deploy
You need to ssh to the dm server, to build the application, you need to do
```
ssh <your-host>
eae dmapps
./build.sh generate_trading_samples
```

## Register with Data Manager
The purpose of this step is to let Data Manager know you have this data application.