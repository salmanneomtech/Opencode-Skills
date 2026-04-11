# AWS Serverless

Expert guidance for AWS serverless services and architecture.

## Core Services

### AWS Lambda

```python
import json
import boto3

def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "body": json.dumps({"message": "Hello!"})
    }
```

### Lambda with Layers

```python
# Add shared dependencies via layers
# /python/lib/python3.9/site-packages available in Lambda
```

### Step Functions

```yaml
# state-machine.asl.json
{
  "StartAt": "FirstState",
  "States": {
    "FirstState": {
      "Type": "Pass",
      "Result": {"key": "value"},
      "Next": "NextState"
    }
  }
}
```

## API Gateway

```yaml
# OpenAPI spec for REST API
openapi: 3.0.0
paths:
  /api/{proxy+}:
    x-amazon-apigateway-any-method:
      uri: arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/{MyFunction.Arn}/invocations
```

## Event-Driven

### S3 Events

```python
def lambda_handler(event, context):
    for record in event["Records"]:
        bucket = record["s3"]["bucket"]["name"]
        key = record["s3"]["object"]["key"]
        # Process file
```

### SNS

```python
import boto3
sns = boto3.client("sns")

sns.publish(
    TopicArn="arn:aws:sns:us-east-1:123456789:MyTopic",
    Message="Alert!",
    Subject="Subject"
)
```

### SQS

```python
import boto3
sqs = boto3.client("sqs")

# Receive message
response = sqs.receive_message(QueueUrl=url)
# Process and delete
sqs.delete_message(QueueUrl=url, ReceiptHandle=receipt)
```

## DynamoDB

```python
import boto3
dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table("Users")

# Put item
table.put_item(Item={"id": "1", "name": "Alice"})

# Get item
response = table.get_item(Key={"id": "1"})

# Query
response = table.query(
    KeyConditionExpression="id = :id",
    ExpressionAttributeValues={":id": "1"}
)
```

## Serverless Framework

```yaml
# serverless.yml
service: my-service

provider:
  name: aws
  runtime: python3.9

functions:
  hello:
    handler: handler.lambda_handler
    events:
      - http:
          path: /hello
          method: get
      - s3: my-bucket
```

## SAM Template

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  MyFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.lambda_handler
      Runtime: python3.9
      CodeUri: .
      Events:
        Api:
          Type: Api
          Properties:
            Path: /api
            Method: GET
```

## Trigger Keywords

- "aws lambda"
- "serverless"
- "api gateway"
- "step functions"
- "dynamodb"
- "s3 event"
- "sam"
- "serverless framework"

## Resources

- [AWS Lambda Docs](https://docs.aws.amazon.com/lambda)
- [Serverless Framework](https://www.serverless.com)
- [SAM](https://docs.aws.amazon.com/serverless-application-model)