# Databricks Taxi Pipeline

A simple bronze → silver → gold pipeline on **Databricks Free Edition**, running on serverless compute as a three-task Databricks Job.

![pipeline](01-pipeline.png)

## What it does

| Layer | Table | What happens | Rows |
|---|---|---|---|
| Bronze | `workspace.demo_pipeline.bronze_trips` | Raw NYC taxi trips from `samples.nyctaxi.trips`, loaded as-is with an `ingested_at` timestamp | 21,932 |
| Silver | `workspace.demo_pipeline.silver_trips` | Removes trips with zero or negative fare or distance, drops duplicates, adds `trip_date` | 21,847 |
| Gold | `workspace.demo_pipeline.gold_daily_trips` | One row per day: trips, revenue, average distance | 60 |

The whole job runs end to end in about 49 seconds (bronze 26s, silver 10s, gold 10s).

## A fun find

The gold table shows a sharp drop on **Jan 23, 2016**: 78 trips against a normal ~360. That was the day New York City banned non-emergency travel because of the blizzard.

![blizzard](02-blizzard.png)

## Project structure

```
notebooks/
  01_bronze   load raw trips
  02_silver   clean and deduplicate
  03_gold     daily summary
01-pipeline.png, 02-blizzard.png   charts used in this README
```

## How to run it

1. Create a free account at Databricks Free Edition.
2. Clone this repo with **Workspace → Create → Git folder**.
3. Run the notebooks in order, or create a Job with three notebook tasks (bronze → silver → gold) on serverless compute.

## Roadmap

- [x] Bronze → Silver → Gold job on serverless
- [ ] Incremental loads with MERGE instead of overwrite
- [ ] Data quality checks that stop the job on bad data
- [ ] Automated deploys with Databricks Asset Bundles and GitHub Actions

## Author

Deepak Jonnadula, Data Engineer (AWS, PySpark, Airflow, Databricks)
[Medium](https://medium.com/@deepakjonnadula2406) · [LinkedIn](https://linkedin.com/in/deepak-jonnadula-049935182) · [X](https://x.com/JonnadulaDeepak)
