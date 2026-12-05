AVIVA-INSPIRED LIFE INSURANCE POLICY INTELLIGENCE — SYNTHETIC BATCH DATASET

Purpose: Interview-grade, end-to-end Databricks project (batch only).
ALL records and names are synthetic. This is NOT Aviva customer data.

Source arrangement: 1 full-load CSV + 10 incremental batch CSV files.
All CSVs are deliberately flat, combining event, policy, policyholder, agent and coverage attributes. Gold reconstructs star-schema dimensions and fact transactions.

Use GitHub data_engineering_practice repo to version these sources; version notebooks separately in data_engineering_projects.
Extract only *.csv from GitHub into the Unity Catalog Volume source/ directory (not directly into the managed Bronze table). Keep *.txt in GitHub only.
Full load first; batches 01–10 in numeric order. Append only after successful processing.

Source CSV grain: 1 event/transaction observation per transaction_id per file (with intentional duplicate and updated IDs). Incremental batches can contain new and revised observations.
Silver grain: 1 latest accepted record per transaction_id (SCD Type 1). Changes to policy and customer attributes may also be derived from Silver's processed batch change set.
Gold dim_policy and dim_policyholder: SCD Type 2. dim_agent and dim_coverage: Type 1.
Gold fact_policy_transactions grain: 1 row per transaction_id, with payment_amount as a measure. The fact is NOT a SCD2 table.

Timing: source last_updated is the record delivery/update timestamp; transaction_date is the business event timestamp. policy_last_modified_at / policyholder_last_modified_at are entity-change timestamps. Distinguish these three clocks.

IMPORTANT SCD2 EXERCISE NOTE: Historical dimension joins depend on time-valid source state. For late events, prefer a trusted event-time master snapshot or pre-existing dimension history; do not infer historical versions blindly from denormalized current snapshots. Changes may require replay and affected fact-key re-mapping. See 03_scd2_and_late_data.txt.

Batch 02, 04, 06, 08 and 10 add one new column each. New columns persist in later files.
No Auto Loader or Structured Streaming.
