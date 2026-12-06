# Day 75: Log management with Loki and Promtail

## Overview

On Day 75 of 90DaysOfDevOps, I added centralized Docker log collection to my monitoring stack using Grafana Loki and Promtail.

Earlier, I set up metrics with Prometheus, Node Exporter, cAdvisor, and Grafana. Adding logs gives me both sides of an incident in one place: metrics show when something breaks, and logs show why.

## Objectives

- Trace how container logs move through a logging pipeline
- Deploy Grafana Loki as the log storage backend
- Configure Promtail to collect Docker container logs
- Add Loki as a datasource in Grafana
- Query and count logs with LogQL
- Correlate Prometheus metrics and Loki logs side by side

## 1. Understanding the logging pipeline

Logs move through the stack in this order:

```text
Docker Containers -> Promtail -> Loki -> Grafana -> Engineer
```

- Docker containers write application output to JSON log files on the host.
- Promtail tails those files, parses each line, attaches labels, and pushes them to Loki.
- Loki compresses the log lines into chunks and indexes only their labels.
- Grafana queries Loki and displays logs alongside metric graphs so an engineer can debug from one screen.

### Why Loki does not index full log text

Unlike Elasticsearch, Loki skips full-text indexing. It only builds an index for stream labels and stores the raw log content in compressed chunks. That cuts down on disk space and operational overhead.

The trade-off shows up at query time: searching inside the log text requires scanning the stored chunks. If your label filters or time range are too broad, queries slow down, so picking good labels and narrowing the time window matters.

## 2. Deploying Grafana Loki

Grafana Labs built Loki around the same label-based model Prometheus uses for metrics.

In `loki/loki-config.yml`, I configured a single-node local setup:

- Authentication disabled (`auth_enabled: false`)
- HTTP server listening on port `3100`
- TSDB index store (`store: tsdb`)
- Local filesystem storage for log chunks (`/loki/chunks`)
- Replication factor set to `1`
- A persistent Docker volume (`loki_data`) so logs survive container restarts

I added Loki to `docker-compose.yml`, started the container, and hit `http://localhost:3100/ready` to confirm it returned `ready`.

## 3. Deploying Promtail

Promtail reads Docker's JSON log files from the host, parses each entry, attaches labels, and pushes the logs to Loki.

In `promtail/promtail-config.yml`, I set up:

- HTTP server on port `9080`
- A positions file (`/tmp/positions.yaml`) to track read progress
- Loki as the push target (`http://loki:3100/loki/api/v1/push`)
- A file glob targeting `/var/lib/docker/containers/*/*-json.log`
- The `docker` pipeline stage to parse Docker's JSON log wrapper

### Volume mounts

- `/var/lib/docker/containers` mounted read-only (`:ro`) so Promtail can read host log files without modifying them
- `/var/run/docker.sock` mounted for container metadata discovery
- `promtail-config.yml` mounted into the container

### Why the positions file matters

Promtail records the last line it read from each log file in the positions file. When the container restarts, it picks up from that offset instead of resending old logs from the start.

## 4. Integrating Loki with Grafana

I added Loki as a second datasource in Grafana alongside Prometheus.

- Prometheus handles metrics.
- Loki handles logs.
- Grafana connects to Loki over the shared Docker network at `http://loki:3100`.

After updating the datasource configuration, I restarted Grafana so it loaded Loki. Both datasources are now available in the same UI.

## 5. LogQL: Querying logs

LogQL is Loki's query language. You use it to pick streams by label, filter lines, and calculate log-based metrics.

### Stream selector

Return all Docker logs:

```logql
{job="docker"}
```

### Filter by container

Return logs from one container:

```logql
{container_name="prometheus"}
```

### Keyword search

Find lines containing `error`:

```logql
{job="docker"} |= "error"
```

### Negative filter

Drop lines containing `health`:

```logql
{job="docker"} != "health"
```

### Regular expression filter

Find HTTP 400 to 599 status codes:

```logql
{job="docker"} |~ "status=[45]\\d{2}"
```

### Count logs over time

Count log lines over a 5-minute window:

```logql
count_over_time({job="docker"}[5m])
```

### Log rate

Calculate log lines per second over a 5-minute window:

```logql
rate({job="docker"}[5m])
```

### Top containers by log volume

Show the five containers producing the most logs:

```logql
topk(5, sum by (container_name) (rate({job="docker"}[5m])))
```

## 6. Challenge: Error logs from notes-app

### Find error logs from notes-app in the last hour

Set the Grafana Explore time picker to Last 1 hour and run:

```logql
{container_name="notes-app"} |= "error"
```

This selects the `notes-app` log stream and keeps lines containing `error`.

### Count error logs per minute

```logql
sum by (container_name) (count_over_time({container_name="notes-app"} |= "error" [1m]))
```

This counts matching error lines inside 1-minute windows and groups the totals by `container_name`.

## 7. Correlating metrics and logs in Grafana

Metrics flag anomalies like a CPU spike or rising memory usage. Logs show the stack traces and requests behind them.

### Prometheus query

Container CPU usage over 5 minutes:

```promql
rate(container_cpu_usage_seconds_total{name="notes-app"}[5m])
```

### Loki query

Logs from `notes-app`:

```logql
{container_name="notes-app"}
```

### Split view

Grafana Explore split view puts both queries side by side:

- Left panel: Prometheus metrics
- Right panel: Loki logs

Both panels lock to the same time range, so dragging across a spike on the Prometheus graph zooms the Loki logs straight to that exact moment.

### Why metrics and logs together help during incidents

Having both signals in Grafana cuts out tool-switching and manual timestamp matching during an outage. A metric graph shows when the problem started, and the synced log panel shows what the app printed at that second.

## 8. What I learned

- How Docker container logs flow from host JSON files through Promtail into Loki and Grafana.
- Why Loki indexes only labels rather than full log text, and how broad filters affect query speed.
- Why Promtail needs read-only access to host logs, the Docker socket for metadata, and a positions file to avoid re-reading old logs.
- How to wire Loki and Prometheus together in Grafana over the same Docker network.
- How to write LogQL stream selectors, line filters, and `count_over_time`/`rate` metric queries.
- How synced split view connects a resource spike directly to the application logs behind it.

## 9. Observability stack

The stack now runs six services:

- Prometheus for metrics collection and storage
- Node Exporter for host metrics
- cAdvisor for container metrics
- Grafana for dashboards and log exploration
- Loki for log storage and label indexing
- Promtail for collecting and shipping Docker logs

## Conclusion

Loki and Promtail are now running alongside Prometheus in the Docker Compose stack, so I can inspect resource graphs and container logs from the same Grafana screen and trace spikes straight to the log lines behind them.

Day 75 completed (90DaysOfDevOps)

#90DaysOfDevOps #DevOps #Grafana #Loki #Promtail #Logging #Observability #Docker #Prometheus #CloudComputing #LearningInPublic