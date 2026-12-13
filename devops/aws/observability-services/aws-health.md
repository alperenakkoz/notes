# AWS Health

**AWS Health** provides personalized, real-time visibility into operational events that directly affect your AWS resources—including service disruptions, scheduled maintenance, and account-specific notifications.

## Key Features

* **Personalized Insights**: Unlike the general public AWS status page, AWS Health highlights events affecting *your* specific accounts, Regions, and resources (EC2, RDS, Lambda, etc.).
* **Real-Time & Historical Data**: Tracks open issues, scheduled changes, and up to **90 days** of event history in the **AWS Health Dashboard** for root-cause analysis.
* **Scheduled Events**: Gives advance notice of upcoming maintenance or deprecations so you can plan mitigations.
* **Automation & Integrations**: Integrates with **Amazon EventBridge** (to trigger Lambda, SNS, or auto-remediation workflows) and supports third-party tools like PagerDuty, Opsgenie, and ServiceNow via the **AWS Health API**.
* **Organizational View**: Aggregates health events across all accounts in **AWS Organizations**.

---

## Cost & Support Plan Requirements

* **AWS Health Dashboard & EventBridge Integration**: Free for all AWS accounts.
* **AWS Health API**: Requires an **AWS Business, Enterprise On-Ramp, or Enterprise Support** plan (not available on Basic or Developer Support).

Source: [AWS Health Documentation](https://docs.aws.amazon.com/health/latest/ug/what-is-aws-health.html)
