---
title: "Week 12 Worklog"
date: 2026-12-21
weight: 12
chapter: false
pre: " 1.12. "
---
### Week 12 Objectives

- Learn to describe Amazon S3 data in the AWS Glue Data Catalog and query it with SQL in Amazon Athena.
- Revisit the library example from week 4 to compare retrieving individual loans in DynamoDB with aggregating borrowing history by date.
- Check data completeness before assessing how partitions and file formats affect the amount of data read.

### Tasks to be carried out this week

| Day | Task | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Preparing practice data in Amazon S3 | 21/12/2026 | 21/12/2026 | [Getting started with Athena](https://docs.aws.amazon.com/athena/latest/ug/getting-started.html) · [Data partitioning](https://docs.aws.amazon.com/athena/latest/ug/partitions.html) · [S3, Glue and Athena tutorial on YouTube](https://www.youtube.com/watch?v=Wkpl66NaqEA) |
| Tuesday | Discovering a schema with an AWS Glue crawler | 22/12/2026 | 22/12/2026 | [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html) · [Setting up a crawler](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html) |
| Wednesday | Reconciling SQL results with the source | 23/12/2026 | 23/12/2026 | [Querying with Athena](https://docs.aws.amazon.com/athena/latest/ug/getting-started.html) · [Managing query results](https://docs.aws.amazon.com/athena/latest/ug/querying.html) |
| Thursday | Comparing CSV and Parquet on the same dataset | 24/12/2026 | 24/12/2026 | [Columnar storage](https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html) · [CTAS](https://docs.aws.amazon.com/athena/latest/ug/ctas.html) · [Query statistics](https://docs.aws.amazon.com/athena/latest/ug/query-stats.html) |
| Friday | Reproducing the lab and cleaning up | 25/12/2026 | 25/12/2026 | [Managing partitions](https://docs.aws.amazon.com/athena/latest/ug/partitions.html) · [Athena query results](https://docs.aws.amazon.com/athena/latest/ug/querying.html) · [Monitoring costs](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |

#### Monday · 21/12 · Preparing practice data in Amazon S3

I will create synthetic library data with a loan ID, book ID, loan date and loan duration. I will place two days of records under `loan_date=2026-12-01/` and `loan_date=2026-12-02/`, separate from query results. Before uploading to S3, I will count rows and distinct IDs per day to establish a baseline.

#### Tuesday · 22/12 · Discovering a schema with an AWS Glue crawler

I will create a practice database in the AWS Glue Data Catalog and point a crawler only at the input prefix. I will compare inferred names and types with the sample file, paying attention to book IDs with leading zeros. I will check both date partitions and identify which column comes from the path instead of the file.

#### Wednesday · 23/12 · Reconciling SQL results with the source

I will use Athena to count rows and distinct loan IDs per day. I will add a duplicate to a test copy, rerun the query and identify the repeated ID. If the counts differ, I will also check for nulls before attributing the difference to duplicate records.

#### Thursday · 24/12 · Comparing CSV and Parquet on the same dataset

I will use `CREATE TABLE AS SELECT` to write Parquet data to a separate S3 location. Keeping the records and partition layout consistent, I will select the same columns and compare results and bytes scanned across formats. I will then vary only the date filter to study partition pruning. I will record the actual measurements even if the sample is too small to show much difference.

#### Friday · 25/12 · Reproducing the lab and cleaning up

I will document the sequence for preparing files, updating the catalog and running queries so that I can reproduce the lab. I will add another day and check whether the table recognizes the new partition. I will save the SQL and comparison notes, disable any test schedule, remove lab-only resources and check S3 for both input files and query results.

### Week 12 Achievements (Expected)

- I plan to prepare sample files, a Glue Data Catalog table and SQL checks for daily loan counts.
- I will compare CSV and Parquet using the query, partitions selected, result count and bytes scanned. I will compare efficiency only after confirming the results match.
- I want to explain when a keyed lookup fits an individual user request and when aggregating files is appropriate for reporting.

**Planned exercise**

I will name the table `loans_csv`. Each file contains `loan_id`, `book_id` and `loan_days`. The `loan_date` column comes from the S3 partition. The rows below illustrate the baseline before injecting a duplicate.

| loan_date | loan_id | book_id | loan_days |
| --- | --- | --- | --- |
| 2026-12-01 | L001 | B01 | 3 |
| 2026-12-01 | L002 | B02 | 5 |
| 2026-12-02 | L003 | B01 | 2 |
| 2026-12-02 | L004 | B03 | 4 |

```sql
SELECT loan_date,
       COUNT(*) AS row_count,
       COUNT(DISTINCT loan_id) AS unique_loans,
       SUM(loan_days) AS total_loan_days
FROM loans_csv
GROUP BY loan_date
ORDER BY loan_date;
```

**Expected results for the sample**

| loan_date | row_count | unique_loans | total_loan_days |
| --- | --- | --- | --- |
| 2026-12-01 | 2 | 2 | 8 |
| 2026-12-02 | 2 | 2 | 6 |

If I add a second copy of L003, 2 December will have three rows, two distinct IDs and eight loan days instead of six. This gives me a way to show why counting distinct IDs can produce the right count while the sum is still wrong.
