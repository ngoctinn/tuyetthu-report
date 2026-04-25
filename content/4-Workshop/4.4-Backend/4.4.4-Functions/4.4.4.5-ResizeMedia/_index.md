# Lexi Media Resizer

This function is triggered when a user uploads an image to S3. It resizes the image, normalizes the format, and creates a lighter version for Lexi avatars or internal media.

### 1. Install dependencies

This function requires the image library `sharp` and the S3 SDK:

```bash
cd src/functions/resize-media
npm install sharp @aws-sdk/client-s3
```

### 2. Resource configuration in `template.yaml`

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

### 3. Handler (`handler.ts`)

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

### 4. Result

This function keeps uploaded images small and consistent for Lexi, which is useful for avatars, internal media, and other static assets shown in the app.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

---

[Back to the function list](../)
