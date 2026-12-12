# Prometheus

is an open-source **systems monitoring and alerting toolkit** originally built at SoundCloud.

Prometheus collects and stores its metrics as time series data. It's a **timeseries database**.

Main features;

* a multi-dimensional data model with time series data identified by metric name and key/value pairs
* PromQL, a flexible query language to leverage this dimensionality
* no reliance on distributed storage; single server nodes are autonomous
* time series collection happens via a pull model over HTTP
* pushing time series is supported via an intermediary gateway
* targets are discovered via service discovery or static configuration
* multiple modes of graphing and dashboarding support

Prometheus values reliability.\
You can always view what statistics are available about your system, even under failure conditions.

**If you need 100% accuracy, such as for per-request billing, Prometheus is not a good choice as the collected data will likely not be detailed and complete enough.**

In such a case you would be best off using some other system to collect and analyze the data for billing, and Prometheus for the rest of your monitoring.

<figure><img src="../../../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

1. Prometheus scrapes metrics from **instrumented jobs**, either directly or via an intermediary push gateway for short-lived jobs.
2. **Grafana** or other API consumers can be used to visualize.
3. It stores all scraped samples locally and runs rules over this data to either aggregate and record new time series from existing data or generate alerts.

***

#### Amazon Managed Service for Prometheus(AMP)

Amazon Managed Service for Prometheus (AMP) is a Prometheus-compatible monitoring service for container infrastructure and application metrics.

AMP is a fully-managed Prometheus Server Environment

**AMP makes it easy for customers to securely monitor container environments at scale.**

**You can use Amazon Managed Service for Grafana (AMSG)** to visualize data within AMP.

**You can also use AWS Distro for OpenTelemetry (ADOT)** to ingest application metrics from your environment with AMP.

<figure><img src="../../../../.gitbook/assets/getting-started-blog.png" alt=""><figcaption></figcaption></figure>

***

#### Grafana

is an open source analytics and interactive visualization web app. Commonly used along with timeseries databases like; Prometheus, InfluxDB or graphite.

***

#### Amazon Managed Service for Grafana

AMG is a fullt managed and secure data visualization service that you can use to instantly query, correlate and visualize operation metrics, logs and traces from multiple sources.
