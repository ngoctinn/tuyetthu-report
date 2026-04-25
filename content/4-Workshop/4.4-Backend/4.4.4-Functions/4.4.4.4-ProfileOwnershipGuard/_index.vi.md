# Bộ kiểm tra ownership cho Profile của Lexi

Hàm này xác thực người dùng đang đăng nhập và chỉ cho phép họ cập nhật dữ liệu hồ sơ của chính mình. Cách làm này phù hợp cho các luồng profile, onboarding và progress tracking của Lexi.

### 1. Cài đặt thư viện

```bash
cd src/functions/profile-ownership-guard
npm install @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb
```

### 2. Cấu hình tài nguyên trong `template.yaml`

```yaml
ProfileOwnershipGuardFunction:
  Type: AWS::Serverless::Function
  Properties:
    FunctionName: profile-ownership-guard
    Runtime: nodejs22.x
    Handler: handler.handler
    MemorySize: 256
    Timeout: 15
    CodeUri: src/functions/profile-ownership-guard/
    Policies:
      - DynamoDBCrudPolicy:
          TableName: !Ref ProfileTable
```

### 3. Mã nguồn xử lý (`handler.ts`)

```typescript
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, GetCommand, UpdateCommand } from '@aws-sdk/lib-dynamodb';

const client = new DynamoDBClient({ region: process.env.AWS_REGION || 'ap-southeast-2' });
const docClient = DynamoDBDocumentClient.from(client);

function getCallerIdentity(event: any) {
  const sub = event.identity?.sub || event.identity?.claims?.sub;
  if (!sub) throw new Error('Unauthorized');
  return sub;
}

export const handler = async (event: any): Promise<string> => {
  const callerSub = getCallerIdentity(event);
  const { profileId, payload, tableName } = JSON.parse(event.arguments.payload || '{}');

  const current = await docClient.send(new GetCommand({
    TableName: tableName,
    Key: { profileId },
  }));

  if (!current.Item) {
    return JSON.stringify({ success: false, error: 'Profile not found' });
  }

  if (current.Item.ownerSub !== callerSub) {
    return JSON.stringify({ success: false, error: 'Unauthorized' });
  }

  await docClient.send(new UpdateCommand({
    TableName: tableName,
    Key: { profileId },
    UpdateExpression: 'SET #data = :data, updatedAt = :now',
    ExpressionAttributeNames: { '#data': 'profileData' },
    ExpressionAttributeValues: {
      ':data': payload,
      ':now': new Date().toISOString(),
    },
  }));

  return JSON.stringify({ success: true, profileId });
};
```

### 4. Kết quả

Hàm này giúp Lexi giữ quyền sở hữu dữ liệu rõ ràng: người dùng chỉ sửa được hồ sơ của chính mình, còn các cập nhật onboarding và progress cũng đi theo cùng một cơ chế kiểm tra.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

---

[Quay lại danh sách các hàm](../)
