---
title: "Create DynamoDB tables"
weight: 2
chapter: false
pre: "<b>5.2.2. </b>"
---

DynamoDB stores report and business data according to the backend design. Identify keys and access patterns before creating tables.

### Lab procedure

1. Open Amazon DynamoDB.
2. Select Tables → Create table.
3. Enter the table name.
4. Configure the partition key.
5. Configure the sort key, if required.
6. Configure capacity mode.
7. Create the table.
8. Configure secondary indexes if needed.
9. Verify the table and indexes.
10. Repeat for the remaining tables.

### Recorded deployment context

LostLink uses nine DynamoDB tables in Sydney. Three have DynamoDB Streams enabled. Do not assume that the existing `precheck-reports` table belongs to LostLink.

### Deployment configuration to verify

| Setting | Configuration |
| --- | --- |
| Table name and purpose | Use the table for the relevant access pattern, such as `lostfound-app-Reports` for reports or `lostfound-app-Claims` for claims. |
| Partition key / type | String. Use the table’s partition key, such as `reportId` for `lostfound-app-Reports`. |
| Sort key / type | String where defined, such as `SK` for `lostfound-app-Claims`. The reports table has no sort key. |
| Capacity mode, secondary indexes | On-demand (`PAY_PER_REQUEST`), with 5 global secondary indexes and no local secondary indexes across the 9 tables. |
| Table ARN / Region | Copy the ARN from the table details in `ap-southeast-2`. |

Apply the settings for each table’s key schema and access patterns.
