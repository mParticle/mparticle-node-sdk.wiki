## SQS Data Ingestion

The mParticle platform can receive large volumes of data sent to an [Amazon SQS](https://aws.amazon.com/sqs/) queue - use this page to learn how to do so with the objects provided in the mParticle Python SDK.

### 1. Boto 3 Setup

In order to post messages to an SQS queue you'll need to be familiar with the AWS SDK for Python. You can [read more about Boto here](https://boto3.readthedocs.io/en/latest/guide/quickstart.html), or jump to the code samples below.

### 2. AWS Authentication

mParticle uses IAM Roles to authenticate and permit SQS message-sends. The role you specify will be permitted to send messages only for _your_ organization's mParticle account - contact mParticle to have your role set up.

See how to use the `AssumeRole` API with Boto3 here: https://boto3.readthedocs.io/en/latest/guide/configuration.html#assume-role-provider

Additionally, you must identify to which mParticle _Input_ each `Batch` object should be assigned based on the Input's API key (see below).

### 3. Constructing a `Batch`

SQS data ingestion allows you to send lists of `Batch` objects, or singular `Batch` objects, following the same schema as our HTTP server-to-server API. Use the models provided by the Python SDK to construct your `Batch` objects before serializing them for transmission to AWS.

Set the `api_key` property of each `Batch` to assign it to an mParticle _Input_, as well as the `environment` property:

```python
batch = Batch()
batch.api_key = 'REPLACE ME'
batch.environment = 'development'
```

Contact to mParticle's implementation team and consult your mParticle data plan to determine which events, user attributes, device or user identities, and other Batch properties to include in your upload. 

Similar to the mParticle HTTP server-to-server API, you may send a single `Batch` object or a list of `Batch` objects in a single SQS message.

### 4. Serialize and Transmit to SQS

#### Serialize the `Batch` objects into a JSON message

```python
# Include multiple batches per upload 
batches = [batch]

# or just send a single batch
# batches = batch

# Serialize the upload - SQS allows for up to 256KB per message
message = json.dumps(mparticle.ApiClient.sanitize_for_serialization(batches))
```

#### Retrieve a reference to the queue

```python
sqs = boto3.resource('sqs')
# mParticle to provide the queue name
queue = sqs.get_queue_by_name(QueueName='REPLACE ME')
```


#### Upload the message

mParticle requires the following SQS message attributes to be included with each message:

| Key               | Value             | Data Type |
|-------------------|-------------------|-----------|
| `message-type`    | `s2sbatch`        | `String`  |
| `message-format`  | `json/text`       | `String`  |
| `message-version` | `2` | `String`  |

```python
response = queue.send_message(MessageBody=message, 
    MessageAttributes= { #these attributes are required
        'message-type':{
            'StringValue':'s2sbatch',
            'DataType':'String'
        },
        'message-format':{
            'StringValue':'json/text',
            'DataType':'String'
        },
        'message-version':{
            'StringValue':'2',
            'DataType':'String'
        }
    }
)
```

### Full Code Sample

```python
# follow the AWS SDK Quickstart to set up your environment: https://boto3.readthedocs.io/en/latest/guide/quickstart.html
import boto3, mparticle, json
from mparticle import AppEvent, SessionStartEvent, SessionEndEvent, Batch, ApiClient

batch = Batch()
batch.api_key = 'REPLACE ME'
batch.environment = 'development'

# construct a batch object per user
app_event = AppEvent('Hello World', 'navigation')
batch.events = [SessionStartEvent(), app_event, SessionEndEvent()]
batch.user_attributes = {'eyes':'brown','favorite_sports':['football','tennis']} 

# Include multiple batches per upload 
batches = [batch]

# or just send a single batch
# batches = batch

# Serialize the upload - SQS allows for up to 256KB per message
message = json.dumps(ApiClient.sanitize_for_serialization(batches))
sqs = boto3.resource('sqs')

# mParticle to provide the queue name
queue = sqs.get_queue_by_name(QueueName='REPLACE ME')
response = queue.send_message(MessageBody=message, 
    MessageAttributes= { #these attributes are required
        'message-type':{
            'StringValue':'s2sbatch',
            'DataType':'String'
        },
        'message-format':{
            'StringValue':'json/text',
            'DataType':'String'
        },
        'message-version':{
            'StringValue':'2',
            'DataType':'String'
        }
    }
)
```