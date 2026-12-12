# EventBridge

**Amazon EventBridge** is a serverless event bus service that enables you to easily connect **different applications**, **services**, and **systems** using events. It allows you to **publish, filter, route**, and **process events** between AWS services, your applications, and external SaaS providers. EventBridge can receive events from **AWS services** (over 100 built-in sources), **custom applications**, and **external APIs**, and route them to targets like **Lambda functions**, **SNS topics**, **Step Functions**, **SQS queues**, or even **other event buses**.

One of its key features is the ability to decouple applications through the **publish-subscribe model**, allowing systems to react to specific events asynchronously, making your architecture more flexible and scalable.

EventBridge also supports **archiving and replaying events** for better troubleshooting and auditability, and allows for **event filtering** to process only relevant data, enabling fine-grained control over which events trigger certain actions.

***

#### The anatomy of an event

The top-level fields listed here will always appear in every single event.\
The contents of fields appearing under **detail** will vary based on what AWS Cloud service emits the event.

* **version :**&#x42;y default, this is set to `0` (zero) in all events.
* **id :** A unique value is generated for every event.
* **detail-type :**&#x49;dentifies fields and values that appear in the `detail` field.
* **source:** Identifies the service that sourced the event.
* **account:** 12-digit number identifying the AWS account.
* **time:** The event timestamp.
* **region:** AWS region where the event originated.
* **resources:** JSON array containing ARNs that identify resources involved in the event.
* **detail:** JSON object containing data provided by the Cloud Service.\
  Can contain up to 50 fields nested several levels deep.

```json
{
  "version": "0",
  "id": "6a7e8feb-b391-4ef7-e9f1-bf3703467718",
  "detail-type": "EC2 Instance State-change Notification",
  "source": "aws.ec2",
  "account": "121212121212",
  "time": "2020-05-22T14:22:48Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0"
  ],
  "detail": {
    "instance-id": "i-1234567890abcdef0",
    "state": "terminated"
  }
}
```

***

#### Scheduled Expressions

You can create **EventBridge rules that trigger on a schedule**. You can think of them as **serverless cron jobs**.

* All scheduled events use the **UTC time zone**
* The **minimum precision** for schedules is **1 minute**
* EventBridge supports **cron expressions** and **rate expressions**

**Cron Expressions**

* Provide **very fine-grained control**
* Useful when you need specific times, days, or complex schedules
* Uses a cron format with fields such as:
  * Minutes
  * Hours
  * Day of Month
  * Day of Week
  * Year

**Rate Expressions**

* **Easy to set**
* **Not as fine-grained** as cron expressions
* Used for fixed intervals: Hours, minutes, days only one of them.

***

#### CloudTrail Events

Not all AWS services emit **CloudWatch Events**. For other AWS services, we can use **CloudTrail**.

Turning on **CloudTrail** allows **EventBridge** to track changes to AWS services made by:

* API calls
* Actions performed by AWS users

The **detail-type** for CloudTrail events is: **“AWS API Call via CloudTrail”**

**AWS API call events larger than 256 KB** in size are **not supported**

***

#### Event Patterns

Event Patterns are used to **filter what events should be used** to pass along to a target.

You can filter events by providing **the same fields and values** found in the original Events.

Let us say we want to create a rule that only reacts to when an EC2 instance is terminated.

```json
{
  "version": "0",
  "id": "6a7e8feb-b491-4cf7-a9f1-bf3703467718",
  "detail-type": "EC2 Instance State-change Notification",
  "source": "aws.ec2",
  "account": "111122223333",
  "time": "2020-12-22T18:43:48Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0"
  ],
  "detail": {
    "instance-id": "i-1234567890abcdef0",
    "state": "terminated"
  }
}
```

We would just supply the following as the **Event Pattern**.

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["terminated"]
  }
}
```

How to match?

**Prefix Matching**

Match on the prefix of a value in the event source.

```json
{ "region": [{ "prefix": "ca-" }] }
```

**Exists Matching**

Matching works on the presence or absence of a field in the JSON.

```json
{ "c-count": [{ "exists": false }] }
```

**Anything-but Matching**

Matches anything **except** what’s provided in the rule.

```json
{ "state": [{ "anything-but": ["stopped", "overloaded"] }] }
```

**Empty Value Matching**

For strings, use `""` to match empty values.\
For other values, use `null`.

```json
{ "eventVersion": [""] }
```

```json
{ "responseElements": [null] }
```

**Numeric Matching**

Matches against numeric operators: `<`, `>`, `=`, `<=`, `>=`.

```json
{ "x-limit": [{ "numeric": [">", 0, "<=", 5] }] }
```

**IP Address Matching**

Matching is available for both IPv4 and IPv6 addresses.

```json
{ "source-ip": [{ "cidr": "10.0.0.0/24" }] }
```

**Complex Example with Multiple Matching**

Combine multiple matching rules into a more complex event pattern.

```json
{
  "time": [{ "prefix": "2017-10-02" }],
  "detail": {
    "state": [{ "anything-but": "initializing" }],
    "c-count": [{ "numeric": ["<", 10] }],
    "x-limit": [{ "anything-but": [100, 200, 300] }]
  }
}
```

***

### **EventBridge Rules**

You specify **up to five Targets** for a single rule. Commonly targeted AWS Cloud Services:

* Lambda Function
* SQS queue
* SNS topic
* Firehose delivery stream
* ECS Task

You may have some additional fields to **select the target**, e.g.:

* Lambda Function
* Lambda Alias
* Lambda Version

You can specify what gets passed along by changing **Configure Input**. This acts as sort of a filter.

#### **Configure input**

* **Matched events** : The entire event pattern text is passed to the target when the rule is triggered. Just pass everything.
* **Part of the matched event**: Only the part of the event text that you specify is passed to target. $.detail
* **Constant (JSON text)**: Send static content instead of the matched event data. (Mocked JSON). eg. {"Success": true}
* **Input transformer**: You can transform for the event text a different format of a **string** or a **JSON** object.

You can map fields from the event data to variables. Then you can use those variables in a string or JSON object and that is what gets passed along.

You can’t use these as variable names (reserved by AWS):

* aws.events.rule-arn
* aws.events.rule-name
* aws.events.event

***

#### Partner Event Sources

A list of third-party service providers can be integrated to work with EventBridge. Events will emit from the service provider into your Event Bus.

[https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-saas.html](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-saas.html)

***

### **Schema Registry**

EventBridge Schema Registry allows you to **create, discover, and manage OpenAPI schemas** for events on EventBridge.

**What is a schema?**\
A schema is an outline, diagram, or model. Schemas are often used to describe the structure of different types of data.

**Why would you want a schema of the events in your EventBridge event bus?**

So you can see if the structure of the events have **changed over time**. This makes it easier for developers to know what data to expect from a type of event so it’s easier to integrate into applications.

So we can download **Code Bindings** for various languages to make it easier for developers to work with events in their code. A **Code Binding** is when the schema is wrapped in a programming object. This standardizes how to work with event data in the code, leading to fewer bugs and easier discovery of data.

By installing the **AWS Toolkit** for VSCode you can easily **View Schemas** and install **Code Bindings**.

***

#### **Limits and Quotas:**

1. **Event Publish API Requests**:
   * The maximum number of API requests for **event publishing** varies by region, ranging from **2,500 to 10,000 requests per second** depending on the AWS region.
2. **Event Buses**:
   * You can have up to **100 event buses per AWS account**, providing flexibility for managing different event flows.
3. **Connections**:
   * EventBridge supports up to **3,000 connections** to API Destinations per AWS account. This allows you to integrate a large number of external systems.
4. **Targets per Rule**:
   * Each EventBridge rule can route events to **up to 5 targets**. This allows for multi-target processing for a single event, such as triggering multiple Lambda functions or posting to SNS, SQS, and other services.
5. **API Destinations**:
   * You can have up to **3,000 API Destinations** in your account, enabling the forwarding of events to external systems or APIs.
6. **Rule Limits**:
   * EventBridge supports **up to 300 rules per event bus**, giving you plenty of flexibility in how you filter and route events.
