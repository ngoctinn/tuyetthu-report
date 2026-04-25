# Lexi Vocabulary Processor

This function normalizes an incoming word or phrase, looks up the canonical record in DynamoDB, and returns the learning data in a consistent shape for Lexi.

### 1. Install dependencies

```bash
cd src/functions/vocabulary-processor
npm install @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb
```

### 2. Resource configuration in `template.yaml`

```yaml
VocabularyProcessorFunction:
  Type: AWS::Serverless::Function
  Properties:
    FunctionName: vocabulary-processor
    Runtime: nodejs22.x
    Handler: handler.handler
    MemorySize: 512
    Timeout: 30
    CodeUri: src/functions/vocabulary-processor/
    Policies:
      - DynamoDBReadPolicy:
          TableName: !Ref VocabularyTable
```

### 3. Handler (`handler.ts`)

```typescript
import { DynamoDBClient, QueryCommand, ScanCommand } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient } from '@aws-sdk/lib-dynamodb';

const client = new DynamoDBClient({ region: process.env.AWS_REGION || 'ap-southeast-2' });
const docClient = DynamoDBDocumentClient.from(client);

async function findVocabularyInDB(query: string, tableName: string): Promise<any | null> {
  if (!query) return null;

  const exact = await docClient.send(new QueryCommand({
    TableName: tableName,
    IndexName: 'term',
    KeyConditionExpression: 'term = :term',
    ExpressionAttributeValues: { ':term': { S: query } },
  }));
  if (exact.Items?.length) return exact.Items[0];

  const scan = await docClient.send(new ScanCommand({
    TableName: tableName,
    FilterExpression: 'contains(term, :q) OR contains(alias, :q)',
    ExpressionAttributeValues: { ':q': { S: query } },
  }));

  return scan.Items?.[0] ?? null;
}

export const handler = async (event: any) => {
  const { query, tableName } = JSON.parse(event.arguments.payload || '{}');
  const match = await findVocabularyInDB(query, tableName);

  if (!match) {
    return JSON.stringify({ success: false, error: 'Not found' });
  }

  return JSON.stringify({
    success: true,
    item: match,
  });
};
```

### 4. Result

This function helps Lexi turn user input into a normalized record, which keeps the vocabulary page and learning suggestions consistent across frontend and backend.

---

[Back to the function list](../)
