# Prometheus & Grafana

Prometheus and Grafana form a widely used open-source observability stack for **time-series metrics collection** and **dashboard visualization**, with fully managed AWS equivalents (**AMP** and **AMG**).

```text
Instrumented Targets / Pushgateway
        │  HTTP Scrape (Pull) / ADOT Remote Write
        ▼
Prometheus Server  (or Amazon Managed Service for Prometheus — AMP)
        │  PromQL Queries
        ▼
Grafana            (or Amazon Managed Grafana — AMG)
```

---

## Prometheus

**Prometheus** is an open-source systems monitoring and alerting toolkit (originally built at SoundCloud) that stores metrics as **time-series data**.

### Key Features

* **Multi-Dimensional Data Model**: Identifies time series by metric name and key/value labels.
* **PromQL**: Flexible query language for aggregating, slicing, and alerting on time-series data.
* **Autonomous Single-Server Nodes**: No reliance on distributed storage for core operation.
* **Target Discovery**: Discovers scrape targets dynamically via service discovery or static configuration.

### Metric Collection: Pull Scraping vs. Pushgateway

| Mode | Mechanism | Best Used For |
| --- | --- | --- |
| **Pull (Default)** | Prometheus scrapes `/metrics` endpoints over HTTP on a schedule | Long-running services, containers, and infrastructure nodes |
| **Push (Pushgateway)** | Jobs push metrics to an intermediate Pushgateway, which Prometheus scrapes | Short-lived batch or cron jobs that exit before a scrape interval |

### How Prometheus Works

1. Prometheus scrapes metrics from instrumented targets (or a Pushgateway).
2. Scraped samples are stored locally and evaluated against recording and alerting rules.
3. **Grafana** (or other API consumers) queries Prometheus to visualize dashboards.

<figure><img src="../../../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

> **Warning:** Prometheus prioritizes reliability and availability over 100% per-request completeness—it is **not** suited for exact per-request billing, where a dedicated transactional or billing system should be used.

---

## Grafana

**Grafana** is an open-source analytics and visualization web application commonly used with time-series databases such as **Prometheus**, **InfluxDB**, and **Graphite** to build dashboards, correlate signals, and manage alerts.

---

## Self-Managed vs. AWS-Managed Monitoring

| Capability | Self-Managed Open Source | AWS-Managed Service |
| --- | --- | --- |
| **Metrics Storage & Alerting** | **Prometheus** (single-server nodes you deploy, scale, and maintain) | **Amazon Managed Service for Prometheus (AMP)** — fully managed, Prometheus-compatible monitoring for container infrastructure and application metrics at scale |
| **Visualization & Dashboards** | **Grafana** (self-hosted web application) | **Amazon Managed Grafana (AMG)** — fully managed, secure Grafana service for querying, correlating, and visualizing operational metrics, logs, and traces across multiple data sources |

---

## Amazon Managed Service for Prometheus (AMP) & Managed Grafana (AMG)

* **AMP** integrates with **AWS Distro for OpenTelemetry (ADOT)** and Prometheus agents to ingest metrics at scale.
* **AMP** pairs seamlessly with **Amazon Managed Grafana (AMG)** for unified operational visualization across metrics, logs, and traces.

<figure><img src="../../../../.gitbook/assets/getting-started-blog.png" alt=""><figcaption></figcaption></figure>
