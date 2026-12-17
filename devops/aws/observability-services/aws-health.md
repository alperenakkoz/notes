# AWS Health

**AWS Health** provides personalized, real-time visibility into operational events that directly affect your AWS resources—including service disruptions, scheduled maintenance, and account-specific notifications.

Source: [AWS Health Documentation](https://docs.aws.amazon.com/health/latest/ug/what-is-aws-health.html)

---

## Key Features

* **Personalized Insights**: Unlike the general public AWS status page, AWS Health highlights events affecting *your* specific accounts, Regions, and resources (EC2, RDS, Lambda, etc.).
* **Real-Time & Historical Data**: Tracks open issues, scheduled changes, and up to **90 days** of event history in the **AWS Health Dashboard** for root-cause analysis.
* **Scheduled Events**: Provides advance notice of upcoming maintenance or deprecations so you can plan mitigations proactively.
* **Organizational View**: Aggregates health events across all accounts in **AWS Organizations** from a central management or delegated administrator account.
* **Automation & Integrations**: Integrates natively with **Amazon EventBridge** (to trigger Lambda, SNS, or auto-remediation workflows) and connects to third-party incident tools such as PagerDuty, Opsgenie, and ServiceNow via the **AWS Health API**.

---

## Cost & Support Plan Requirements

| Interface | Pricing | Required AWS Support Plan |
| --- | --- | --- |
| **AWS Health Dashboard** | Free | All plans (Basic, Developer, Business, Enterprise On-Ramp, Enterprise) |
| **Amazon EventBridge Integration** | Free | All plans |
| **AWS Health API** | Included with support plan | **Business**, **Enterprise On-Ramp**, or **Enterprise Support** *(not available on Basic or Developer)* |

> **Tip:** On the exam, if a company on the **Basic** or **Developer** Support plan needs automated alerts for AWS Health events, use **AWS Health + Amazon EventBridge** (free on all plans) rather than the **AWS Health API**.
