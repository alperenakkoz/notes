# Cloudtrail

**AWS CloudTrail** is a **governance, compliance, operational auditing, and risk auditing** service that enables you to log, continuously monitor, and retain account activity related to actions across your AWS infrastructure. It provides deep insights into **API calls** made on your account, helping you to **track user activity**, detect anomalies, and meet security and compliance requirements. CloudTrail is essential for **security auditing**, **resource tracking**, and **troubleshooting issues**, making it a key component in securing and maintaining the integrity of your AWS environment.

***

#### **Key Features of AWS CloudTrail:**

1. **API Call Recording**:\
   CloudTrail records **API calls** made on your AWS account, capturing detailed information about **who** made the request, **when** the request was made, **from which source IP**, and **what parameters** were included in the request. It helps organizations track exactly what actions were taken on their AWS resources. This information is crucial for **auditing** and **investigating security incidents** or unexpected behaviors in your environment.
2. **Data Captured**:\
   Each event captured by CloudTrail includes a detailed **log file** containing important information such as:
   * **Caller identity**: Who made the request (IAM user, role, or root account).
   * **Event time**: When the API call was made.
   * **Source IP address**: Where the request originated from.
   * **Request parameters**: Specific parameters passed with the API request.
   * **Response elements**: The response returned from AWS, including status codes, error messages, or success indicators.
3. **Log Files Storage**:\
   CloudTrail allows you to **store event logs** in **Amazon S3**, providing a durable, scalable, and secure way to retain log files for as long as needed (with configurable retention policies). These logs are used for continuous monitoring and for historical audits, helping organizations meet governance and compliance requirements.
4. **Event History**:\
   CloudTrail provides an **Event History** feature that allows you to search through and filter **API events** from the last 90 days. This is particularly useful for investigating specific events, such as unauthorized changes to resources, access patterns, or any other unusual activities. You can query this event history using filters such as event name, user identity, resource type, or specific timeframes.
5.  **Integration with Other AWS Services**:

    * **Amazon CloudWatch Logs**: CloudTrail can be integrated with **CloudWatch Logs** to stream logs in real-time for more granular monitoring, alerting, and analytics.
    * **AWS Lambda**: CloudTrail can trigger **Lambda functions** to automatically respond to specific activities or events that occur on your account (e.g., sending alerts, auto-remediation actions).
    * **Amazon SNS**: CloudTrail can send notifications through **SNS** if certain events occur, allowing you to trigger automated workflows or alert stakeholders.



***

#### **AWS CloudTrail Limits & Explanation**

**1. Event Selector:**

Event selectors are a feature that allows you to **customize which events** CloudTrail logs, allowing you to focus on the most relevant API actions. For example, you can define event selectors to log specific data events (like Amazon S3 object-level operations) or management events (such as EC2 instance state changes). This helps reduce noise in your logs and ensures you're capturing only the events that matter to your governance and compliance needs.

* **Event Selector Limit**:
  * **5 event selectors per trail**: A CloudTrail trail can have a maximum of 5 event selectors. These can be configured to capture different types of events across your AWS resources (e.g., data events for S3 or Lambda, or management events for EC2).
  * **250 data sources**: Across all event selectors in a trail, you can configure a maximum of 250 different data sources (such as individual S3 buckets or Lambda functions) to capture detailed API activity. If you exceed this, you'd need to adjust or prioritize the data sources you want to monitor.

**2. Trail Limitations:**

* **5 Trails per Region**:\
  You can create up to **5 trails per region**. A trail defines the settings for logging API calls across your AWS environment, so this limit means you can have up to five different trails per AWS region for different monitoring or logging use cases.

**3. Event Lookup:**

* **2 TPS (Transactions per second) for Event Lookup**:\
  When you’re querying the **event history** (using the `lookup-events` API call), you’re limited to **2 TPS** (transactions per second). This means CloudTrail can process up to 2 lookup events per second. For large-scale queries or high-volume environments, this could be a limiting factor.

**4. Event Size and Limitations:**

* **256KB Event Size Limit**:\
  The **total size of a CloudTrail event** (i.e., the event data that CloudTrail logs for each API call) cannot exceed **256KB**. If an event exceeds this size, CloudTrail will truncate the event and only store the first 256KB of it. In newer versions, CloudTrail has a **total event size limit**, meaning if the entire event (including metadata) is larger than 256KB, it will be restricted.
* **50 MB Compressed Limit for Log Files**:\
  CloudTrail log files that are delivered to S3 are **compressed** into **zip archives**. The compressed file cannot exceed **50 MB** before being uploaded to S3. If the event log data exceeds this size, CloudTrail will split it into multiple **zip archives** (with a limit of 50MB per archive).

**5. API Transaction Limits:**

* **10 TPS for GET, LIST, and DESCRIBE API Calls**:\
  For querying API calls related to CloudTrail logs (e.g., getting event logs, listing events, describing trails), you are allowed **10 transactions per second (TPS)** for these **GET**, **LIST**, and **DESCRIBE** API calls.
* **1 TPS for Other API Calls**:\
  For other **CloudTrail API calls**, such as creating or updating trails or modifying settings, there is a limit of **1 TPS**. This ensures that high-throughput operations like listing or describing events don’t overload the system while still providing a reasonable throughput for administrative tasks.

**6. Advanced Event Selector:**

* **500 Conditions Limit**:\
  CloudTrail **Advanced Event Selectors** allow you to apply more granular filters to select the events you want to log. This includes using **conditions** such as specific event names, resource types, or user identifiers. With **advanced event selectors**, you can define up to **500 conditions** to refine which events get captured based on your needs.
