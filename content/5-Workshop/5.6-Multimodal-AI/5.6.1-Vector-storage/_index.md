---
title: "Set up S3 Vectors and generate an embedding from a sample image"
weight: 1
chapter: false
aliases:
  - "/5-workshop/5.6-multimodal-ai/5.6-multimodal-ai/5.6.1vector-storage/"
pre: "<b>5.6.1. </b>"
---

### Procedure

#### 1. Create a vector bucket

![Vector bucket creation screen](/fcj-workshop-quangiaman/static/images/5-workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/CreateS3VectorBucket.png)
![Name the vector bucket](/fcj-workshop-quangiaman/static/images/5-workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/NameVectorBucket.png)

Store LostLink's semantic search indexes in one vector bucket for easier management. Keep the original images separately in Amazon S3.

#### 2. Create a vector index

![Vector index creation screen](/fcj-workshop-quangiaman/static/images/5-workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/CreateVectorIndex.png)
![Vector index configuration](/fcj-workshop-quangiaman/static/images/5-workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/VectorIndexConfiguration.png)

Repeat the same steps for the `lost-link-eval-images` and `lost-link-processing-v1` vector indexes.

![Created vector indexes](/fcj-workshop-quangiaman/static/images/5-workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/CreatedIndexVectors.png)

Once the indexes are ready, organize the vectors by use case. Use `lost-link-images` for the initial demo, `lost-link-eval-images` for model evaluation, and `lost-link-processing-v1` for the report processing workflow.

#### 3. Prepare a test image and upload it to Amazon S3

![Black backpack](/fcj-workshop-quangiaman/static/images/5-workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/backpack.png)
![Upload the image as an object in the S3 bucket](/fcj-workshop-quangiaman/static/images/5-workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/UploadImageToS3.png)
![Image upload screen](/fcj-workshop-quangiaman/static/images/5-workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/UploadImage.png)

#### 4. Read the image and generate an embedding with Amazon Nova 2 Multimodal Embeddings in CloudShell

```bash
python3 - <<'PY'
import base64, json, boto3

s3 = boto3.client('s3', region_name='ap-southeast-2')
runtime = boto3.client('bedrock-runtime', region_name='us-east-1')

bucket = 'lost-link-data'
key = 'poc/processing/input/backpack.png'

photo = s3.get_object(Bucket=bucket, Key=key)['Body'].read()

request = {
    'taskType': 'SINGLE_EMBEDDING',
    'singleEmbeddingParams': {
        'embeddingPurpose': 'GENERIC_INDEX',
        'embeddingDimension': 1024,
        'image': {
            'format': 'png',
            'source': {
                'bytes': base64.b64encode(photo).decode('ascii')
            }
        }
    }
}

response = runtime.invoke_model(
    modelId='amazon.nova-2-multimodal-embeddings-v1:0',
    contentType='application/json',
    accept='application/json',
    body=json.dumps(request)
)

vector = json.load(response['body'])['embeddings'][0]['embedding']

print(f'OK: Nova returned a {len(vector)}-dimensional vector')
PY
```

![Model output screen](/fcj-workshop-quangiaman/static/images/5-workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/ModelResult.png)

You have set up Amazon S3 Vectors and generated a 1,024-dimensional vector from the sample image using Amazon Nova 2 Multimodal Embeddings. The vector is ready to insert into an index in the next step.
