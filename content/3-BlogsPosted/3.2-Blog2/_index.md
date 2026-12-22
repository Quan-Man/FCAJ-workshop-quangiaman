---
title: "Blog 2"
date: 2026-12-14
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# HANDLING OUT-OF-ORDER EVENTS IN STREAMING SYSTEMS WITH APACHE FLINK ON AWS

**Published Date:** December 14, 2026

## Overview

In real-time data processing systems, events are continuously generated from various sources such as IoT devices, mobile applications, e-commerce transactions, and monitoring systems.

Due to network latency, differences in transmission speed, and data retransmission, events may arrive in a different order from the sequence in which they originally occurred. This can affect the accuracy of time-based aggregation and real-time analytics.

This article introduces an approach to handling out-of-order events using Amazon Kinesis Data Streams, Amazon Managed Service for Apache Flink, and Amazon S3.

## Key Concepts

* **Event Time:** The actual time at which an event occurs at its data source.
* **Processing Time:** The time at which an event is processed by the streaming application.
* **Windowing:** Groups continuous data streams into defined time intervals for aggregation and analysis.
* **Watermark:** Tracks the progress of event time and helps determine when a window is ready to produce results.
* **Allowed Lateness:** Allows a window to accept late-arriving events and update previously generated aggregation results within a configured period.
* **Side Output:** Redirects events that arrive beyond the allowed lateness period to a separate output stream for further investigation or reprocessing.

By combining these mechanisms, Apache Flink can process events according to their original timestamps while balancing processing latency, data completeness, and resource consumption.

## AWS Architecture

The proposed architecture consists of three primary AWS services:

### Amazon Kinesis Data Streams

* Continuously collects streaming events from multiple data sources.
* Distributes records across shards using partition keys.
* Decouples data producers from stream processing applications.

### Amazon Managed Service for Apache Flink

* Processes streaming data received from Amazon Kinesis Data Streams.
* Extracts event timestamps and applies watermark strategies.
* Performs window-based aggregation.
* Handles late-arriving and excessively late events.
* Supports state management, checkpointing, and application recovery.

### Amazon S3

* Stores processed aggregation results.
* Preserves excessively late events for investigation and reprocessing.
* Provides persistent storage for downstream analytics, reporting, and data lake integration.

## Data Processing Workflow

1. **Data Ingestion**

   Data producers continuously send events containing event timestamps to Amazon Kinesis Data Streams.

2. **Event-Time Processing**

   Apache Flink consumes streaming records, extracts event timestamps, generates watermarks, and assigns events to appropriate time windows.

3. **Late Event Handling**

   When a window produces its initial aggregation result, events arriving within the allowed lateness period can update the window and generate corrected results.

   Events arriving beyond the configured period are redirected through a side output stream.

4. **Data Storage**

   Apache Flink writes the processing results to Amazon S3 through two separate outputs:

   * **Main Output:** Stores initial and updated aggregation results.
   * **Late Events Output:** Stores excessively late events for further processing.

   Downstream applications should identify each aggregation window and select the latest valid result to avoid processing multiple versions of the same aggregation.

![AWS Streaming Architecture](/images/3-BlogPosted/aws-flink-streaming-architecture.jpg)

## Implementation Considerations

* Configure watermark strategies according to the characteristics of the incoming data stream.
* Balance processing latency and data completeness when defining allowed lateness.
* Consider the resource requirements of maintaining window state.
* Configure checkpointing and state management to support application recovery.
* Handle duplicate events separately to maintain the consistency of aggregation results.

## Conclusion

Out-of-order events are a common challenge in distributed streaming systems. Apache Flink provides event-time processing, watermarks, windowing, and late-event handling mechanisms to address this problem.

By integrating Amazon Kinesis Data Streams, Amazon Managed Service for Apache Flink, and Amazon S3, developers can design flexible and scalable streaming pipelines that preserve data accuracy while accommodating delayed events.

This architecture can be applied to IoT systems, application monitoring, user behavior analytics, and real-time transaction processing.

## References

1. [Amazon Kinesis Data Streams Documentation](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)

2. [Amazon Managed Service for Apache Flink Documentation](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html)

3. [Apache Flink - Timely Stream Processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/)

## Original Blog Post

https://www.facebook.com/groups/660548818043427/?multi_permalinks=2370537873711171

**Tags:** #AWS #ApacheFlink #AmazonKinesis #AmazonS3 #StreamingProcessing #RealTimeAnalytics #FCAJ #AWSStudyGroup
