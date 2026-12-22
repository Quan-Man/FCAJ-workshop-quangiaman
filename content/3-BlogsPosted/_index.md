---
title: "Blogs Posted"
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

### [Blog 1 - WHY IS AWS LAMBDA SOMETIMES SLOW TO RESPOND? THE COLD START STORY BEHIND “OPENING UP SHOP”](3.1-blog1/)

Why might a search for a lost wallet take longer the first time and return almost instantly on the next try? Using a coffee stand opening for the day, I explain cold and warm starts in AWS Lambda. I show how to read `Init Duration` and `Duration` in CloudWatch Logs and when to consider lighter initialization code, Provisioned Concurrency or SnapStart.

### [Blog 2 - HANDLING OUT-OF-ORDER EVENTS IN STREAMING SYSTEMS WITH APACHE FLINK ON AWS](3.2-blog2/)

A transaction takes place at 9:59 a.m. but reaches the system at 10:01 a.m. If the previous hour’s report is already out, where should that transaction count? Let's follow an event from **Amazon Kinesis Data Streams** through **Amazon Managed Service for Apache Flink to Amazon S3**. I explain how Flink uses event time to assign the transaction to the correct window, how watermarks help determine when to emit results and how late arrivals are handled. I also show how downstream applications can distinguish an updated total from the original to avoid double counting.

### [Blog 3 - GEOGRAPHICAL DATA CHANGES OVER TIME: DESIGNING AN AWS ARCHITECTURE FOR ADMINISTRATIVE BOUNDARY AND LOCATION MANAGEMENT](3.3-blog3/)

A store stays at the same coordinates, yet the province in its address changes. How can we report last year’s sales using both the boundaries in effect at the time of each sale and the map we use today? Using Hà Giang and Tuyên Quang as an example, I describe how **Slowly Changing Dimension Type 2 (SCD Type 2)** preserves each boundary version and its effective dates. A spatial join then identifies which region contained a location on a given date. I explain how Apache Iceberg and Amazon Athena support historical reporting and how PostgreSQL with PostGIS serves location queries for the application.
