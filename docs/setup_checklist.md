# tap_dev setup checklist

## Databricks workspace
- [x] Databricks Free Edition account created and workspace accessible
- [x] Serverless compute available (Serverless Starter Warehouse)

## Unity Catalog
- [x] Catalog `tap_dev` created
- [x] Schemas `bronze`, `silver`, `gold` created under `tap_dev`
- [x] Volume `tap_dev.bronze.landing` created
- [x] Owners and grants checked (`SHOW GRANTS`, `DESCRIBE ... EXTENDED`)
- [x] Table and column comments added to `tap_dev.bronze.orders`
- [ ] Table comments reapplied after the job overwrites the table (or added to the notebook)

## Data
- [x] Folder `/Volumes/tap_dev/bronze/landing/2026-12-07/` created
- [x] Olist CSVs uploaded (9 files; the main file is `orders.csv`, not `olist_orders_dataset.csv`)
- [x] `orders.csv` loaded into `tap_dev.bronze.orders` with a `run_date` column

## Git and notebook
- [x] Git folder `databrick_delya_med` connected to `kishoren006/databrick_delya_med`
- [x] Databricks GitHub app installed on the repo with access to `databrick_delya_med`
- [x] Notebook `olist_ingest.ipynb` committed and pushed to `main`
- [x] Notebook uses `env` and `run_date` widgets

## Job
- [x] Job `olist_bronze_ingest` created with task `ingest_orders`
- [x] Task source is Git, branch `main`, path `olist_ingest.ipynb`
- [x] Parameters set: `env` = `dev`, `run_date` = `2026-12-07`
- [x] Job run succeeded and displayed the sample rows

## Sharing
- [ ] Teammate granted `USE CATALOG` on `tap_dev`
- [ ] Teammate granted `USE SCHEMA` on the schemas they need
- [ ] Teammate granted `SELECT` on the tables they need
- [ ] Access confirmed from the teammate's account (must be in the same workspace)
