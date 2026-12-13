# Prometheus & Grafana

## Prometheus

**Prometheus** is an open-source systems monitoring and alerting toolkit (originally built at SoundCloud) that stores metrics as **time-series data**.

### Key Features

* Multi-dimensional data model (metric name + key/value labels).
* **PromQL**: Flexible query language for aggregating and alerting on time-series data.
* Autonomous single-server nodes with no reliance on distributed storage.
* Pull-based metric scraping over HTTP (with optional Pushgateway for short-lived batch jobs).
* Target discovery via service discovery or static configuration.

> **Info:** Prometheus prioritizes reliability and availability over 100% per-request completeness—it is not suited for exact per-request billing, where a dedicated transactional/billing system should be used.

<figure><img src="../../../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

1. Prometheus scrapes metrics from instrumented targets (or a Pushgateway).
2. Scraped samples are stored locally and evaluated against recording and alerting rules.
3. **Grafana** (or other API consumers) queries Prometheus to visualize dashboards.

---

## Amazon Managed Service for Prometheus (AMP)

**AMP** is a fully managed, Prometheus-compatible monitoring service for container infrastructure and application metrics at scale.

* Integrates with **AWS Distro for OpenTelemetry (ADOT)** and Prometheus agents to ingest metrics.
* Pairs seamlessly with **Amazon Managed Grafana (AMG)** for visualization.

<figure><img src="../../../../.gitbook/assets/getting-started-blog.png" alt=""><figcaption></figcaption></figure>

---

## Grafana & Amazon Managed Grafana (AMG)

* **Grafana**: Open-source analytics and visualization web application commonly used with time-series databases like Prometheus, InfluxDB, and Graphite.
* **Amazon Managed Grafana (AMG)**: Fully managed, secure Grafana service on AWS for querying, correlating, and visualizing operational metrics, logs, and traces across multiple data sources.
