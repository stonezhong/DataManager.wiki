# Indexes

* [Applications](#Applications)
* [Schedulers](#Schedulers)
* [Pipelines](#Pipelines)

# Applications
```
Name:        Import Trading Data
description: Import daily trading data.
Location:    hdfs:////etl/apps/generate_trading_samples/1.0.0.0
```

# Schedulers
```
Name:     daily-trading
Category: daily-trading
Context:  {"dt": "{{due.strftime('%Y-%m-%d')}}"}
Team:     Trading
Interval: 1 DAY
Start:    2020-12-02 00:00:00
```

# Pipelines
## task: import-trading-data-nasdaq
```
name: import-trading-data-nasdaq
type: other
Application: Import Trading Data
Task Arguments: {"action": "import-data", "market": "NASDAQ", "data_root":"hdfs:///data"}
```
