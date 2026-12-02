# Day 73: Introduction to Observability and Prometheus

## Overview

After provisioning infrastructure with Terraform, configuring hosts with Ansible, and packaging apps in Docker, the next question is straightforward: how do you tell whether everything is healthy once it goes live, and how do you diagnose a 3 AM outage?

On Day 73 of the **#90DaysOfDevOps** challenge, I started the five-day observability module. I studied how observability differs from standard monitoring, broke down the three core telemetry pillars, launched Prometheus inside Docker Compose, scraped both Prometheus itself and a sample web app, practiced PromQL queries, and checked how Prometheus manages local time-series storage.

---

## Task 1: Understanding Observability

### What Observability Means

Observability measures how accurately you can figure out what is happening inside a running system just by examining the outputs it sends out. When services slow down or fail in production, good telemetry lets engineers inspect system behavior without guessing or deploying emergency debug builds.

### Observability vs. Traditional Monitoring

Traditional monitoring and observability solve two different problems during an incident:

* **Traditional monitoring** tracks known failure conditions through static thresholds and alert rules. It tells you *when* something crosses a bad limit, such as disk space hitting 90% or a health check failing.
* **Observability** gives you the raw telemetry needed to ask ad-hoc questions about unfamiliar problems. Instead of stopping at an alert, you can slice, query, and connect data across services to figure out *why* a failure happened.

### The Three Pillars of Observability

1. **Metrics**
   Metrics are numeric values recorded at fixed intervals over time. Because numbers are compact to store and fast to aggregate, metrics work well for dashboards and automated alerts.
   * *Examples:* CPU load, resident memory usage, HTTP request counts, error rates, and network throughput.
   * *Tools:* Prometheus, Datadog, AWS CloudWatch.

2. **Logs**
   Logs are timestamped event records written by applications, containers, and operating systems whenever specific actions or errors occur.
   * *Examples:* Application stack traces, failed database connection messages, login events, and system daemon output.
   * *Tools:* Grafana Loki, ELK Stack (Elasticsearch, Logstash, Kibana), Fluentd.

3. **Traces**
   Traces map the full path of an individual request as it moves through multiple microservices. Each step (or span) records timing data, making it clear where latency builds up.
   * *Examples:* Tracking an API checkout call across an auth service, inventory service, and payment gateway.
   * *Tools:* OpenTelemetry, Jaeger, Zipkin.

### Why DevOps Teams Rely on All Three

Using only one telemetry type leaves blind spots during an outage:

* **Metrics** show *what* is broken (for example, 5xx errors spiking on `/api/users`).
* **Traces** pinpoint *where* the bottleneck sits (for example, a downstream payment call stalling for 12 seconds).
* **Logs** explain *why* it failed (for example, an exact database connection timeout stack trace).

### Planned Observability Stack Architecture (Days 73–77)

Over the next five days, I will build out this complete telemetry pipeline:

```text
[Sample App] ---> metrics ---> [Prometheus] ------> [Grafana Dashboards]
[Sample App] ---> logs ------> [Promtail] --------> [Loki] --------> [Grafana]
[Sample App] ---> traces ----> [OTEL Collector] --> [Grafana / Trace View]
[Linux Host] ---> metrics ---> [Node Exporter] ---> [Prometheus]
[Containers] ---> metrics ---> [cAdvisor] --------> [Prometheus]
```

---

## Task 2: Setting Up Prometheus with Docker

I created a dedicated workspace directory named `observability-stack` so all configuration files for Days 73 through 77 live in one place:

```bash
mkdir observability-stack && cd observability-stack
```

### Initial Configuration and Compose Setup

First, I wrote `prometheus.yml` to scrape metrics every 15 seconds, evaluate rules on the same 15-second cycle, and collect Prometheus's own internal telemetry on port `9090`.

Next, I configured `docker-compose.yml` using the official `prom/prometheus:latest` image with port `9090` published, the config file mounted into `/etc/prometheus/prometheus.yml`, a named volume (`prometheus_data`) mapped to `/prometheus`, and `restart: unless-stopped` enabled.

After running `docker compose up -d`, I opened `http://localhost:9090` in my browser and checked **Status > Targets**. The `prometheus` job appeared with a green `UP` status.

---

## Task 3: Understanding Prometheus Concepts

### Pull-Based Scrape Targets

Instead of waiting for services to push metrics over the network, Prometheus uses a pull model. At every `scrape_interval`, it sends an HTTP GET request to each configured target's `/metrics` endpoint and ingests the plain-text response.

### Core Metric Types

* **Counter:** A cumulative number that only goes up (and only resets to zero if the monitored process restarts). Best for tracking total HTTP requests served or total exceptions thrown.
* **Gauge:** A point-in-time snapshot that can move up or down. Best for tracking active user sessions, current memory consumption, or CPU temperature.
* **Histogram:** Counts observations into configurable numeric buckets (such as requests finishing under `100ms`, `500ms`, or `1s`), letting Prometheus compute latency percentiles on the server side.
* **Summary:** Tracks total sample counts and sums while computing quantiles directly inside the client application before scraping.

### Labels and Time Series

Labels are `key="value"` pairs attached to a metric name to break data down by dimensions, such as HTTP method, route, or status code (`prometheus_http_requests_total{handler="/api/v1/query", code="200"}`). Each unique combination of a metric name and its label set forms an independent time series.

### Counter vs. Gauge

| Feature | Counter | Gauge |
| :--- | :--- | :--- |
| **Direction** | Increases monotonically (resets only on process restart) | Moves both upward and downward |
| **What it tracks** | Cumulative totals over time | Current state at the moment of scraping |
| **Typical query function** | `rate()` or `increase()` | Direct value, `avg_over_time()`, `min()`, or `max()` |
| **Real-world example** | Total completed orders or total HTTP requests | Available system RAM or active database connections |

### Exploring Built-In Metrics in the UI

I tested four initial queries inside the Prometheus expression browser (`http://localhost:9090/graph`):

* `count({__name__=~".+"})` – Returns the total number of active time series Prometheus is currently tracking.
* `process_resident_memory_bytes` – Shows how much physical RAM (in bytes) the Prometheus server process uses.
* `prometheus_http_requests_total` – Lists cumulative HTTP requests handled by Prometheus across every endpoint and status code.
* `prometheus_http_requests_total{handler="/api/v1/query"}` – Narrows the request counter down to calls hitting the query API route.

---

## Task 4: Learning PromQL Basics

PromQL (Prometheus Query Language) lets you filter, transform, and aggregate stored time-series data. Here are the core query patterns I practiced and what each one returned:

1. **Instant Vector (`up`)**
   Returns the latest scraped value for every target. A value of `1` confirms the target is reachable; `0` means the scrape failed.

2. **Range Vector (`prometheus_http_requests_total[5m]`)**
   Fetches all raw data points recorded for that counter over the last five minutes. Range vectors cannot be graphed directly on their own, so they usually feed into functions like `rate()`.

3. **Per-Second Rate (`rate(prometheus_http_requests_total[5m])`)**
   Calculates the average per-second increase of a counter across a five-minute window, turning an ever-growing total into a readable request rate.

4. **Aggregation (`sum(rate(prometheus_http_requests_total[5m]))`)**
   Adds the per-second request rates across all handlers and status codes into a single overall throughput number. (When combining `sum()` and `rate()`, `rate()` always goes inside `sum()` so counter resets are handled properly.)

5. **Arithmetic and Top-K (`process_resident_memory_bytes / 1024 / 1024` and `topk(5, prometheus_http_requests_total)`)**
   Dividing resident bytes twice by `1024` converts memory usage into megabytes. Wrapping a metric in `topk(5, ...)` returns only the five series with the highest current values.

### Challenge Query: Non-200 HTTP Request Rate

To measure the per-second rate of HTTP responses with any status code other than `200` over the past five minutes, I ran:

```promql
rate(prometheus_http_requests_total{code!="200"}[5m])
```

Filtering `code!="200"` selects non-OK responses first, and `rate(...[5m])` computes their per-second frequency over that five-minute window.

---

## Task 5: Adding a Sample Application as a Scrape Target

To monitor an external workload alongside Prometheus itself, I added the `notes-app` container (`trainwithshubham/notes-app:latest`) on port `8000` to the same Docker Compose stack.

### Final `prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "notes-app"
    static_configs:
      - targets: ["notes-app:8000"]
```

### Final `docker-compose.yml`

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=30d'
      - '--storage.tsdb.retention.size=1GB'
    restart: unless-stopped

  notes-app:
    image: trainwithshubham/notes-app:latest
    container_name: notes-app
    ports:
      - "8000:8000"
    restart: unless-stopped

volumes:
  prometheus_data:
```

### Verifying Targets and Traffic

Because Docker Compose places both services on the same bridge network, Prometheus reaches the application directly using its service hostname (`notes-app:8000`).

After reloading with `docker compose up -d`, I generated sample requests:

```bash
curl http://localhost:8000
curl http://localhost:8000
curl http://localhost:8000
```

Opening **Status > Targets** in the Prometheus UI confirmed both `prometheus` and `notes-app` were healthy and reporting `UP`:

![Prometheus Targets Showing All Endpoints UP](./images/prometheus-targets-up.png)

> **Note on Exporters:** Prometheus can only scrape targets that expose metrics in its expected format. Many databases, Linux servers, and third-party tools do not expose a native `/metrics` endpoint, which is why standalone exporters like Node Exporter and cAdvisor are used in production.

---

## Task 6: Prometheus Data Retention and Storage

Prometheus saves all scraped samples inside an embedded Time Series Database (TSDB) stored at `/prometheus` inside the container.

### Checking Disk Usage and TSDB Status

I checked how much space the TSDB directory consumed on disk:

```bash
docker exec prometheus du -sh /prometheus
```

I also inspected **Status > TSDB Status** in the web interface to view active head chunks, series counts, and label cardinality.

### Retention Rules and Persistent Volumes

By default, Prometheus keeps time-series data for **15 days**. Adding `--storage.tsdb.retention.time=30d` and `--storage.tsdb.retention.size=1GB` to the container startup flags extends the age limit to 30 days while capping total disk usage at 1 GB.

* **What happens when retention limits are reached:** Prometheus automatically deletes the oldest TSDB data blocks whenever samples exceed either the configured age limit or the storage cap, preventing the host disk from filling up.
* **Why a Docker volume mount is essential:** Container filesystems are temporary. Mounting the named `prometheus_data` volume to `/prometheus` keeps historical metrics intact whenever you stop, recreate, or upgrade the Prometheus container.

---

## Key Learnings

* Traditional monitoring alerts you when thresholds break, whereas observability gives you metrics, logs, and traces to investigate root causes across distributed services.
* Prometheus pulls metrics over HTTP on a schedule rather than waiting for services to push data.
* Counters track cumulative totals that require functions like `rate()`, while gauges reflect current readings that move both up and down.
* Labels split metrics into distinct time series, allowing targeted filtering and aggregation in PromQL.
* Named Docker volumes and explicit TSDB retention flags protect historical data across container restarts while keeping disk consumption bounded.

---

## What's Next?

With Prometheus collecting baseline metrics, the next steps in this five-day observability block cover:

* **Day 74:** Collecting Linux host and container metrics with Node Exporter and cAdvisor.
* **Day 75:** Building visual dashboards and alerts in Grafana.
* **Day 76:** Centralizing container logs using Promtail and Grafana Loki.
* **Day 77:** Instrumenting distributed traces with OpenTelemetry.

---

**Day 73 Completed – #90DaysOfDevOps**

Special thanks to **Shubham Londhe** and **TrainWithShubham** for putting together this hands-on DevOps learning path.