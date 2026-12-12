# AWS API Gateway

**AWS API Gateway** is a **fully managed service** provided by Amazon Web Services that enables developers to **create, publish, maintain, monitor, and secure APIs** for backend services. It serves as a front door for applications to access data, business logic, or functionality from your backend services—whether they are running on AWS Lambda, Amazon EC2, or any web application.

You can use it to build **RESTful APIs**, **HTTP APIs**, and **WebSocket APIs**, and it automatically handles tasks like traffic management, authorization and access control, monitoring, and API version management.

**1. Fully Managed Infrastructure**

* API Gateway scales automatically based on the number of requests.

**2. Massive Scalability**

* Designed to handle **hundreds of thousands of concurrent API calls**.
* Behind the scenes, it scales elastically to handle any level of demand.

**3. API Creation and Management**

* Supports **staging and versioning**, enabling smooth development and deployment pipelines.

**4. Traffic Management**

* Built-in support for **request throttling**, **quota management**, and **rate limiting**.
* Prevents backend overloads and abusive use.

**5. Authorization and Access Control**

* Supports multiple authentication and authorization mechanisms:
  * **IAM permissions**
  * **Lambda authorizers (custom authentication)**
  * **Cognito user pools** (for user sign-up, sign-in, and access control)
* Fine-grained access control for each API endpoint and method.

**6. CORS (Cross-Origin Resource Sharing)**

* Full support for **CORS** configuration to allow or restrict cross-origin requests from browsers.
* Essential for frontend applications (like React, Angular, etc.) accessing APIs from different domains.

**7. Monitoring and Logging**

* Integration with **Amazon CloudWatch** for:
  * Logging request/response data
  * Setting up **metrics, alarms**, and **dashboards**
* Helps track latency, error rates, request counts, and more.

**8. Throttling and Quotas**

* **Throttling**: Limits the steady-state rate and burst rate of incoming requests to protect backend systems.
* **Quotas**: Set maximum number of requests a client can make over a period (e.g., per day/week).

**9. Caching (Optional, Paid Feature)**

* You can enable **response caching** at the API Gateway level to reduce backend load and improve performance.
* Managed via **cache keys** and TTL settings.

***

#### Priced by; Number of Requests and the data transfer size, Cache Memory Size if has any.

For websocket you priced for number of messages sent and the data transfer size,&#x20;

[https://aws.amazon.com/api-gateway/pricing/](https://aws.amazon.com/api-gateway/pricing/)

***

