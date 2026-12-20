---
title: "Thiết lập S3 Vectors và tạo embedding từ ảnh mẫu"
weight: 1
chapter: false
aliases:
  - "/vi/5-Workshop/5.6-multimodal-ai/5.6-multimodal-ai/5.6.1vector-storage/"
pre: "<b>5.6.1. </b>"
---

### Các bước thực hiện

#### 1. Tạo Vector Bucket.

![Giao diện tạo Vector Bucket](/fcj-workshop-quangiaman/static/images/5-Workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/CreateS3VectorBucket.png)
![Đặt tên cho Vector Bucket](/fcj-workshop-quangiaman/static/images/5-Workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/NameVectorBucket.png)

Bucket này để lưu tập trung các index của LostLink phục vụ cho luồng tìm kiếm ngữ nghĩa trong cùng một bucket để dễ quản lý. Ảnh gốc vẫn được lưu riêng trên Amazon S3.

#### 2. Tạo Vector Index.

![Giao diện tạo Vector Index](/fcj-workshop-quangiaman/static/images/5-Workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/CreateVectorIndex.png)
![Cấu hình Vector Index](/fcj-workshop-quangiaman/static/images/5-Workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/VectorIndexConfiguration.png)

Thực hiện tương tự với Vector Index `lost-link-eval-images` và `lost-link-processing-v1`
![Các Index Vector đã tạo](/fcj-workshop-quangiaman/static/images/5-Workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/CreatedIndexVectors.png)

Sau khi thành công, hệ thống sẽ có thể tổ chức dữ liệu vector theo mục đích sử dụng: `lost-link-images` cho demo ban đầu, `lost-link-eval-images` cho đánh giá mô hình và `lost-link-processing-v1` cho luồng xử lý tin đăng.

#### 3. Chuẩn bị hình ảnh thử nghiệm và upload lên Amazon S3.
![Balo đen](/fcj-workshop-quangiaman/static/images/5-Workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/backpack.png)
![Upload ảnh lên S3 bucket object](/fcj-workshop-quangiaman/static/images/5-Workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/UploadImageToS3.png)
![Màn hình upload ảnh](/fcj-workshop-quangiaman/static/images/5-Workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/UploadImage.png)


#### 4. Đọc và embedding hình ảnh bằng model Amazon Nova 2 Multimodal Embeddings qua CloudShell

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

print(f'OK: Nova trả về vector {len(vector)} chiều')
PY
```

![Màn hình hiển thị kết quả](/fcj-workshop-quangiaman/static/images/5-Workshop/5.6-Multimodal-AI/5.6.1-Image-analysis/ModelResult.png)


Chúc mừng bạn đã hoàn thành bước thiết lập Amazon S3 Vectors và tạo thành công vector 1.024 chiều từ ảnh mẫu bằng Amazon Nova 2 Multimodal Embeddings! Vector này đã sẵn sàng để nạp vào index ở bước tiếp theo.
