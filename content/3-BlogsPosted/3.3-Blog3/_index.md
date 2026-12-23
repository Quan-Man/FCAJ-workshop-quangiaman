---
title: "Blog 3"
date: 2026-12-14
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# GEOGRAPHICAL DATA CHANGES OVER TIME: DESIGNING AN AWS ARCHITECTURE FOR ADMINISTRATIVE BOUNDARY AND LOCATION MANAGEMENT

In e-commerce, logistics, tourism, and market analytics systems, geographical data plays an important role in location identification, regional classification, and spatial analysis.

However, administrative divisions, geographical boundaries, and location names may change over time. Directly replacing historical records with updated information can result in the loss of historical data and reduce analytical accuracy.

This article proposes an AWS-based geographical data management architecture that combines spatial processing and historical data management to maintain data consistency over time.

### Key points to know:

* **Spatiotemporal Data Modeling:** Combines spatial and temporal information to manage locations, administrative boundaries, and geographical data versions.

* **Slowly Changing Dimension Type 2 (SCD Type 2):** Preserves historical records by maintaining multiple data versions with their validity periods instead of overwriting existing information.

* **Spatial Join:** Determines the administrative area of a location based on its geographical coordinates and boundary geometries.

* **Amazon EventBridge and AWS Step Functions:** Schedule, orchestrate, and automate geographical data update pipelines.

* **AWS Lambda and AWS Glue:** Collect, standardize, detect changes, and process geographical data.

* **Amazon Location Service:** Enriches location information through Geocoding, Reverse Geocoding, and place search capabilities.

* **Amazon S3 and Apache Iceberg:** Store analytical data, manage data versions, and support queries against retained historical snapshots.

* **Amazon Athena:** Enables historical data analysis across different versions of administrative boundaries.

* **Amazon RDS for PostgreSQL with PostGIS:** Provides spatial data storage, indexing, and query capabilities for applications.

### System workflow:

* Collect geographical data and detect changes.
* Standardize and enrich location information.
* Manage historical changes using SCD Type 2.
* Update geographical relationships through Spatial Join.
* Store analytical data in Amazon S3 and Apache Iceberg.
* Synchronize processed data with PostgreSQL/PostGIS for application queries.
* Provide data access through Amazon Athena and Amazon API Gateway.

This architecture is particularly useful for systems that manage geographical data over extended periods. For example, following the merger of Ha Giang and Tuyen Quang provinces, the system can preserve historical analysis based on their former administrative boundaries while also supporting aggregated analysis under the new boundaries.

Furthermore, Incremental Processing, Spatial Indexing, Selective Enrichment, and Partition Pruning can help improve processing performance and optimize AWS operating costs.

### Blog Image

![AWS geographical data management blog](blog-3.jpg)

### Blog Link

[Blog post published in AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2370543403710618/)

![Post on Facebook](prove-blog.png)

### References

* [Resolution No. 202/2025/QH15 on Provincial Administrative Reorganization](https://vanban.chinhphu.vn/default.aspx?classid=1&docid=213930&orggroupid=1&pageid=27160)
* [Implement Slowly Changing Dimensions Type 2 using Apache Iceberg](https://aws.amazon.com/blogs/big-data/implement-historical-record-lookup-and-slowly-changing-dimensions-type-2-using-apache-iceberg/)
* [Amazon S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/versioning-workflows.html)
* [AWS Step Functions Integration with AWS Glue](https://docs.aws.amazon.com/step-functions/latest/dg/connect-glue.html)
* [Amazon Location Service Places](https://docs.aws.amazon.com/location/latest/developerguide/places.html)
* [Managing Spatial Data with PostGIS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.PostGIS.html)
* [Querying Geospatial Data in Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/querying-geospatial-data.html)
