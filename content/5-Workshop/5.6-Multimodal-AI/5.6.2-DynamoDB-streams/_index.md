---
title: "Configure DynamoDB Streams and a Lambda trigger"
weight: 2
chapter: false
aliases:
  - "/5-workshop/5.6-multimodal-ai/5.6-multimodal-ai/5.6.2-dynamodb-streams/"
pre: "<b>5.6.2. </b>"
---

DynamoDB Streams is intended to provide data change events for processing new or updated reports.

### Procedure

#### 1. Open Amazon DynamoDB

![Amazon DynamoDB console](../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/OpenDynamoDB.png)

Identify `lost-link-ai-processing-lab` as the source table. It stores the AI processing status for each report.

#### 2. Open the stream settings by selecting **Turn on** under **Exports and streams**

![Turn on DynamoDB Streams](../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/ExportAndStream.png)

Enable change tracking on the AI processing table so that status updates generate events.

#### 3. Enable DynamoDB Streams

![DynamoDB Streams setup screen](../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/TurnOnScreen.png)

A success notification appears after the stream is enabled.

![Success notification](../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/StreamTurnedOn.png)

Capture item changes and include the updated item in `NewImage` so the filter can read its new status.

#### 4. Open the Processing Lambda function

![Processing Lambda function screen](../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/LambdaAddTrigger.png)

#### 5. Select DynamoDB and choose **Add trigger**

![Add a DynamoDB trigger](../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/AddTrigger.png)

#### 6. Configure the trigger

![Trigger configuration](../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/ConfigTrigger.png)

Configure the trigger to use the stream for the `lost-link-ai-processing-lab` table as the function's event source.

#### 7. Configure event filtering

```json
{
  "dynamodb": {
    "NewImage": {
      "processing_status": {
        "S": ["PENDING"]
      }
    }
  }
}
```

![Add the status filter](../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/AddFilterEvent.png)

#### Results

DynamoDB Streams captures changes to the `lost-link-ai-processing-lab` table. The filter forwards only events with a new status of `PENDING` to the `lost-link-processing-v2` Lambda function for AI processing. Updates to `PROCESSING`, `READY`, or `FAILED` do not trigger the function again.

To test the configuration, create a sample report with an image and a status of `PENDING`. Check the logs in CloudWatch and confirm that the report moves to `READY` if processing succeeds.
