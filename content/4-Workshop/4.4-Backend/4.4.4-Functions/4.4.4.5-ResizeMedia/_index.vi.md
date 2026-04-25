# Bộ xử lý hình ảnh cho Lexi

Hàm này được kích hoạt khi người dùng tải ảnh lên S3 để thu nhỏ kích thước, chuẩn hóa định dạng và tạo phiên bản nhẹ hơn cho avatar hoặc media nội bộ của Lexi.

### 1. Cài đặt thư viện

Hàm này yêu cầu thư viện xử lý hình ảnh `sharp` và SDK của S3:

```bash
cd src/functions/resize-media
npm install sharp @aws-sdk/client-s3
```

### 2. Cấu hình tài nguyên trong `template.yaml`

```yaml
ResizeMediaFunction:
  Type: AWS::Serverless::Function
  Properties:
    FunctionName: resize-media
    Runtime: nodejs22.x
    Handler: handler.handler
    MemorySize: 512
    Timeout: 60
    CodeUri: src/functions/resize-media/
    Policies:
      - S3CrudPolicy:
          BucketName: !Ref MediaBucket
```

### 3. Mã nguồn xử lý (`handler.ts`)

```typescript
import { S3Handler } from 'aws-lambda';
import { S3Client, HeadObjectCommand, PutObjectCommand, GetObjectCommand } from '@aws-sdk/client-s3';
import sharp from 'sharp';

const s3Client = new S3Client({});

const MAX_DIMENSION = 1280;
const JPEG_QUALITY = 85;

export const handler: S3Handler = async (event) => {
  for (const record of event.Records) {
    const bucket = record.s3.bucket.name;
    const key = decodeURIComponent(record.s3.object.key.replace(/\+/g, ' '));

    const parts = key.split('/');
    if (parts.length < 3 || parts[0] !== 'incoming') {
      console.warn(`Skip — unexpected path format: ${key}`);
      continue;
    }

    const entityId = parts.slice(1, parts.length - 1).join('/');
    const originalFilename = parts[parts.length - 1];
    const baseName = originalFilename.replace(/\.[^.]+$/, '');
    const destKey = `media/${entityId}/${baseName}.jpg`;

    try {
      const head = await s3Client.send(new HeadObjectCommand({ Bucket: bucket, Key: key }));
      const contentType = head.ContentType || '';
      if (!['image/jpeg', 'image/png', 'image/webp'].includes(contentType)) {
        console.error(`Unsupported content type: ${contentType} for ${key}`);
        continue;
      }

      const s3Obj = await s3Client.send(new GetObjectCommand({ Bucket: bucket, Key: key }));
      const chunks: Uint8Array[] = [];
      for await (const chunk of s3Obj.Body as any) chunks.push(chunk);
      const originalBuffer = Buffer.concat(chunks);

      const resizedBuffer = await sharp(originalBuffer)
        .rotate()
        .resize(MAX_DIMENSION, MAX_DIMENSION, { fit: 'inside', withoutEnlargement: true })
        .jpeg({ quality: JPEG_QUALITY, progressive: true })
        .toBuffer();

      await s3Client.send(new PutObjectCommand({
        Bucket: bucket,
        Key: destKey,
        Body: resizedBuffer,
        ContentType: 'image/jpeg',
      }));

      console.log(`Done: compressed media saved to ${destKey}`);
    } catch (err) {
      console.error(`Error processing ${key}:`, err);
    }
  }
};
```

### 4. Kết quả

Hàm này giúp Lexi giữ ảnh tải lên nhỏ gọn và đồng nhất hơn, rất hữu ích cho avatar, media nội bộ hoặc các tài sản tĩnh khác cần hiển thị trong ứng dụng.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

---

[Quay lại danh sách các hàm](../)
