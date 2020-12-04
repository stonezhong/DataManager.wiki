# Application
```
Name:        Import Trading Data
description: Import daily trading data.
Location:    hdfs:////etl/apps/generate_trading_samples/1.0.0.0
```

# Pipeline
## task: import-trading-data-nasdaq
```
name: import-trading-data-nasdaq
type: other
Application: Import Trading Data
Task Arguments: {"action": "import-data", "market": "NASDAQ", "data_root":"hdfs:///data"}
```
