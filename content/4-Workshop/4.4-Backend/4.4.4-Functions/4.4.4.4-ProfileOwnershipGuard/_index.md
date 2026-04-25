# Lexi Profile Ownership Guard

This function validates the signed-in user and only allows them to update their own profile data. That pattern fits Lexi's profile, onboarding, and progress-tracking flows.

### 1. Install dependencies

```bash
cd src/functions/profile-ownership-guard
npm install @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb
```

### 2. Resource configuration in `template.yaml`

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

### 3. Handler (`handler.ts`)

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

### 4. Result

This function keeps ownership clear in Lexi: each user can only update their own profile, while onboarding and progress updates follow the same permission check.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

---

[Back to the function list](../)
