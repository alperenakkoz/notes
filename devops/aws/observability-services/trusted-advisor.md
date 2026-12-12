# Trusted advisor

**AWS Trusted Advisor** is an online resource optimization and best practices tool designed to help you provision and manage your AWS resources more efficiently. It provides **real-time guidance** to ensure that your AWS environment follows AWS best practices in key areas such as **cost optimization**, **security**, **fault tolerance**, **performance**, and **service limits**. Trusted Advisor analyzes your AWS account against these best practices and provides actionable recommendations, helping you save on costs, improve security, and ensure the high availability and performance of your applications.

***

#### **Key Features of AWS Trusted Advisor:**

1. **Cost Optimization**:\
   AWS Trusted Advisor identifies opportunities for **cost savings** by detecting underutilized resources, unused or orphaned resources, and other inefficiencies in your AWS environment. For example, it may suggest resizing EC2 instances that are over-provisioned or identifying idle RDS instances that are no longer being used. By following these recommendations, you can lower your overall AWS costs and avoid unnecessary expenditures.
2. **Security**:\
   Trusted Advisor provides security best practices and identifies potential vulnerabilities or misconfigurations in your AWS environment. This includes checking if your IAM policies are too permissive, whether your security groups are properly configured, and if your root account is being used inappropriately. The tool helps ensure that your environment is more secure by following **AWS security guidelines**.
3. **Fault Tolerance**:\
   Trusted Advisor evaluates your environment for **high availability** and **fault tolerance**. For example, it checks if you have appropriate **multi-AZ deployments** for critical services like EC2 and RDS, or whether you have proper backups and disaster recovery strategies in place. It provides guidance on how to architect your resources to minimize the risk of service disruptions or data loss.
4. **Performance**:\
   Trusted Advisor also helps optimize the performance of your AWS resources by suggesting improvements related to **instance types**, **storage configurations**, and **networking settings**. This ensures that your resources are **right-sized** to handle your application’s workloads without over-provisioning or under-provisioning, leading to improved overall application performance.
5. **Service Limits**:\
   Trusted Advisor keeps track of your AWS resource **usage and service limits**. It provides alerts when you approach or exceed the resource limits for services such as EC2, S3, or RDS, helping you avoid service disruptions caused by hitting resource caps. By monitoring your usage against AWS limits, Trusted Advisor helps you plan and scale your resources more efficiently.

***

#### **Traffic Light System (Green, Yellow, Red)**:

AWS Trusted Advisor uses a **color-coded system** to indicate the urgency and importance of each recommendation:

* **Green**:
  * This status indicates that everything is **compliant with best practices**, and no action is needed. Your AWS environment is optimized in the area being evaluated, and there are no improvements required at the moment.
* **Yellow** (Investigation Recommended):
  * A yellow status suggests that **improvements or further investigation** are recommended. While not an immediate concern, there may be **opportunities for optimization** or areas where your environment could be improved. For example, if Trusted Advisor flags underutilized EC2 instances, it’s a signal that you should consider resizing them, but it’s not necessarily an urgent issue.
* **Red** (Action Recommended):
  * This indicates that an issue has been identified that requires **immediate action**. For example, you might be violating security best practices, such as using overly permissive IAM roles or not enabling multi-AZ for a critical service like RDS. Red recommendations are urgent and should be addressed as soon as possible to prevent potential problems or security risks.
