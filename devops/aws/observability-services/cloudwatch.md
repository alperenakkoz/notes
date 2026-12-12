# CloudWatch

**AWS CloudWatch is a monitoring solution for your AWS resources**

CloudWatch is an **umbrella service** meaning that it is really a **collection of monitoring tools** as follows:

**Logs** — any custom log data, Application Logs, Nginx Logs, Lambda Logs

**Metrics** — Represents a time-ordered set of data points. A variable to monitor.\
eg. Memory Usage

**Events** — trigger an event based on a condition\
eg. every hour take snapshot of server\
(now known as **Amazon EventBridge**)

**Alarms** — triggers notifications based on metrics which breach a defined threshold

**Dashboards** — create visualizations based on metrics

ServiceLens — visualize and analyze the health, performance, availability of your app in a single place

Container Insights — collects, aggregates, and summarizes metrics and logs from your containerized apps and microservices

Synthetics — test your web-apps to see if they’re broken

Contributor Insights — view the top contributors impacting the performance of your systems and applications in real-time

👏 **All CloudWatch Services Build Off Of CloudWatch Logs!**

<figure><img src="../../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

***

## CloudWatch Logs

**CloudWatch Logs** is used to **monitor, store, and access** your log files.\
CloudWatch is a **centralized log management service**.

**Export Logs to S3**: You can export logs to S3 to do things like perform custom analysis.

**Stream to Elasticsearch Service (ES):** You can stream logs to an ES cluster in near real-time to have more robust full-text search or use with the ELK stack.

**Stream CloudTrail Events to CloudWatch Logs:** You can turn on CloudTrail to stream event data to a CloudWatch Log Group.

**Log Security:** By default, log groups are encrypted at rest using SSE. You can use your own Customer Master Key (CMKs) with AWS KMS.

**Log Filtering**: Logs can be filtered using a Filtering Syntax and CloudWatch Logs has a sub-service called **CloudWatch Insights**.

**Log Retention :**&#x42;y default, logs are **kept indefinitely and never expire**.\
You can adjust the retention policy for each log group by:

* keeping the indefinite retention
* choosing a retention period between **1 day to 10 years**

Most AWS services are integrated with CloudWatch Logs. Logging of services sometimes needs to be turned on or requires the IAM permissions to write to CloudWatch Logs.

***

### Log Groups

A collection of log streams. Its common to name logs groups with the forward slash syntax.

/Company/prod/app , /Company/prod/Db etc.

You can set retention on a log group between never expire and 10 years.

***

#### Log Streams

A log stream represents a **sequence of events** from an **application or instance being monitored**. You can create Log Streams manually but generally this is automatically done by the service you are using.

Here is a Log Group for a **Lambda function**.\
You can see here the Log Streams are named after the **running instance**. Lambdas frequently run on new instances so the stream streams contain timestamps.

Example Log Streams (Lambda):

* 2020/07/06/\[$LATEST]ebca38579fac4842b531b260d5c35e0e
* 2020/07/06/\[$LATEST]7679ba0f37b14a3da994cd243963ca60
* 2020/07/06/\[$LATEST]bb7edeb95cb345b48dd151a79367a5d6
* 2020/07/06/\[$LATEST]e1544efd95a4492585b9c8d27ddaea4b
* 2020/07/06/\[$LATEST]36a8ec4dcff746628efae82b41e1cc
* 2020/07/06/\[$LATEST]a06263c73f8242e5a0e35b366b3bbdf9

Here is a Log Group for an **application logs running on EC2**.\
You can see here the Log Streams are named after the **running instance’s Instance ID**.

Example Log Streams (EC2):

* i-0761fcbbdc19ffc8
* i-09239615bc7f3552
* i-06c9e4fb4369e17a4
* i-0450c5ca38bdd125
* i-01a34b0a12504edfa
* i-0e4f5ec7610f21d08

***

#### Log Events

Represents a single event in a log file. Log events can be seen within a Log Stream. You can use filter events to filter out logs based on simple or pattern matching syntax.

***

### Logs Insights

**CloudWatch Logs Insights** enables you to **interactively search and analyze your CloudWatch log data** and has the following advantages:

* More robust filtering than using the simple _Filter events_ in a Log Stream
* Less burdensome than having to export logs to S3 and analyze them via Athena

**CloudWatch Logs Insights** supports all types of logs.

CloudWatch Logs Insights is commonly used via the console to do ad-hoc queries against log groups.

CloudWatch Insights has its own language called: **CloudWatch Logs Insights Query Syntax**\
It has a lot of samples and have saving the queries.

```
filter action="REJECT"
| stats count(*) as numRejections by srcAddr
| sort numRejections desc
| limit 20
```

* A single request can query up to **20 log groups**.
* Queries **time out after 15 minutes**, if they have not completed.
* Query results are **available for 7 days**.

***

#### Logs Insights Discovered Fields

When **CloudWatch Insights** reads logs, it will first analyze the log events and try to structure the content by generating fields that you can then use in your query.

**CloudWatch Logs Insights** inserts the **@** symbol at the start of fields that it generates.

**Five system fields** will be automatically generated:

* **@message** — the raw unparsed log event.
* **@timestamp** — the event timestamp contained in the log event’s timestamp field.
* **@ingestionTime** — the time when the log event was received by CloudWatch Logs.
* **@logStream** — the name of the log stream that the log event was added to.
* **@log** — a log group identifier in the form of `account-id:log-group-name`.

**CloudWatch Logs Insights automatically discovers** fields in logs from AWS services such as:

**Amazon VPC Flow Logs**

`@timestamp, @logStream, @message, accountId, endTime, interfaceId, logStatus, startTime, version, action, bytes, dstAddr, dstPort, packets, protocol, srcAddr, srcPort`

**Amazon Route 53**

`@timestamp, @logStream, @message, edgeLocation, hostZoneId, protocol, queryName, queryTimestamp, queryType, resolverIp, responseCode, version`

**AWS Lambda**

`@timestamp, @logStream, @message, @requestId, @duration, @billedDuration, @type, @maxMemoryUsed, @memorySize`\
With X-Ray: `@xrayTraceId` and `@xraySegmentId`

**AWS CloudTrail**

`eventVersion, eventTime, eventSource, eventName, awsRegion, sourceIPAddress, userAgent ...`\
There are more, you have to check the JSON in the CloudTrail events to see full list

**JSON Logs**

The fields of a JSON log will be turned into fields

**Other Types of Logs**

Fields that CloudWatch Logs Insights doesn't automatically discover, you can use the **parse** command to extract and create ephemeral fields for use in that query.

***

## CloudWatch Metrics

A CloudWatch Metrics represents **a time-ordered set of data points**. It's a **variable** that is monitored **over time**.&#x20;

CloudWatch comes with many **predefined** metrics that are generally name spaced by AWS service. For example;

[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html)

***

### Custom Metrics and High Resolutions

You can publish your own **Custom Metrics** using the **AWS CLI or SDK**.

```bash
aws cloudwatch put-metric-data \
  --metric-name Enterprise-D \
  --namespace Starfleet \
  --unit Bytes \
  --value 231213412 \
  --dimensions HullIntegrity=100, Shield=70, Thrusters=maximum
```

#### **High Resolution Metrics**

When you publish a custom metric, you can define the resolution as either:

* standard resolution (1 minute)
* **high resolution (> 1 minute to 1 second)**

With High Resolution you can track in intervals of:

* **1 second**
* 5 seconds
* 10 seconds
* 30 seconds
* multiple of 60 seconds.

***

### Host Level Metrics

#### Availability of Data

When an AWS Service emits data to CloudWatch, the availability of the data varies based on the AWS service:

| Monitoring Type         | EC2               | Other Services                     |
| ----------------------- | ----------------- | ---------------------------------- |
| **Basic Monitoring**    | 5 minute interval | **1 minute /** 3 minute / 5 minute |
| **Detailed Monitoring** | 1 minute interval | N/A                                |

**Majority of AWS services data availability is 1 minute**

***

#### CloudWatch Agent and Host Level Metrics

Some metrics you might think are tracked by default for EC2 instances are not, and require installing the **CloudWatch Agent**

**Host Level Metrics**

_These are what you get **without installing** the Agent_

* CPU Usage
* Network Usage
* Disk Usage
* Status Checks
  * Underlying Hypervisor status
  * Underlying EC2 instance status

**Agent Level Metrics**

_These are what you get **when installing** the Agent_

* **Memory utilization**
* Disk Swap utilization
* **Disk Space utilization**
* Page file utilization
* Log collection : **The CloudWatch Agent is also used to collect various logs from an EC2 instance and send them to a CloudWatch Log Group**

***

#### CloudWatch Agent Log Collection

The CloudWatch Agent **can send logs running on your EC2 instance** to a CloudWatch Log Group.

To send logs:

1. the Agent Configuration needs to be updated to include the logs
2. the CloudWatch Agent service needs to be restarted.

**The Agent’s configuration file is located at** `/etc/awslogs/awslogs.conf`

```
[application_log]
log_group_name = /example/logs/production
log_stream_name = {instance_id}
datetime_format = %Y-%m-%dT%H:%M:%S.%f
file = /var/www/my-app/current/log/production.log*
```

_You specify the location of the log file and what log group you want the log to be sent to_

```bash
sudo service awslogsd stop
sudo service awslogsd start
```

_Restart CloudWatch Agent so it will send the added log files_

***

#### Installing the CloudWatch Agent

Using **AWS System Manager (SSM) Run Command** onto the target EC2 instance. **You must attach** the **CloudWatchAgentServerRole** to the EC2 instance to be able to run the agent on the instance.

***

## CloudWatch Alarms

A **CloudWatch Alarm** monitors a **CloudWatch Metric** based on a **defined threshold**.

When the alarm breaches (goes outside the threshold), it changes **state**.\
**Metric Alarm States**:

* **OK**: The metric or expression is within the defined threshold.
* **ALARM**: The metric or expression is outside of the defined threshold.
* **INSUFFICIENT\_DATA**: The alarm has just started, the metric is not available, or there isn’t enough data available.
* When the state changes, you can define what **action** the alarm should trigger:
  * **Notification**
  * **Auto Scaling Group**
  * **EC2 Action :** Like shutting down

***

### Anatomy of an Alarm

* **Threshold Condition**:
  * Defines when a datapoint is breached.
  * You can set conditions like "greater than" or "less than" a given threshold value.
* **Metric**:
  * The actual data being measured. In the example, **NetworkIn** refers to the volume of incoming network traffic in **Bytes**. If you monitor every 5 minutes, you divide by 300(seconds) to get the value in **Bytes per second**.
* **Data Point**:
  * Represents the metric's measurement at a given period.
* **Evaluation Periods**:
  * The number of previous periods to evaluate.
* **Period**:
  * How often the alarm checks to evaluate the metric.
* **Datapoints to Alarm**:
  * Defines the number of datapoints that need to breach the threshold in the evaluation period to trigger the alarm. For example, the alarm is triggered if **1 out of 4** datapoints breaches the threshold.
  * This is what triggers the alarm

***

### Alarm Conditions

1. **Defining the Threshold Type**:
   * The most common type is a **Static Threshold**, where you manually set a value as the threshold.
2. **Defining the Condition of the Alarm**:
   * You set the condition for the alarm. Greater, Lower or greater equal, lower equal
3. **Defining the Threshold Value**

For example, You can create a billing alarm that's warns you when you exceed certain dollar amount.

***

#### **Limits and Pricing Details:**

1. **Alarm Actions**:
   * **5 actions per alarm**: Each alarm can trigger multiple actions, like scaling EC2 instances, sending notifications via SNS, or invoking a Lambda function.
2. **Alarms**:
   * **10 free alarms per month** for CloudWatch usage.
   * **5,000 alarms per region per account** (after the free limit, additional costs apply).
3. **Dashboards**:
   * **500 metrics per widget**: You can aggregate up to 500 different metrics on a single widget.
   * **2,500 metrics per dashboard**: A single CloudWatch dashboard can show data from up to 2,500 unique metrics across your environment.
4. **Period Limit**:
   * **Maximum period of 1 day**: For metrics, the maximum time range you can query in a single request is 1 day.
5. **SNS (Simple Notification Service)**:
   * **1,000 emails per month** are free when using SNS with CloudWatch alarms for notifications. Additional email notifications will incur charges.
6. **API Requests**:
   * **1 million API requests per month** are free, which includes API calls to query CloudWatch logs, metrics, and alarms.
7. **Metric Data Storage**:
   * **15 months of metric data storage**: CloudWatch stores your metric data for up to 15 months, allowing for detailed historical analysis.
8. **Logs**:
   * **Unlimited retention for logs**: You can configure CloudWatch to retain logs indefinitely, with the ability to set retention policies to automatically delete logs after a defined period.
