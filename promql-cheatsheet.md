# PromQL cheatsheet

Metric names are the common ones from node_exporter, kube-state-metrics, cAdvisor and typical HTTP server instrumentation. Adjust to your own labels.

## Basics

| Idea | Example |
|---|---|
| Instant selector | `up{job="node"}` |
| Regex match | `http_requests_total{status=~"5.."}` |
| Negative match | `{namespace!~"kube-.*"}` |
| Range selector | `http_requests_total[5m]` |
| Per-second rate of a counter | `rate(http_requests_total[5m])` |
| Total increase in a window | `increase(http_requests_total[1h])` |
| Aggregate and keep labels | `sum by (service) (rate(...))` |
| Aggregate and drop labels | `sum without (pod) (rate(...))` |

## The four golden signals

~~~promql
# Traffic: requests per second per service
sum by (service) (rate(http_server_requests_seconds_count[5m]))

# Errors: share of 5xx responses
sum by (service) (rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
  / sum by (service) (rate(http_server_requests_seconds_count[5m]))

# Latency: p95 from histogram buckets
histogram_quantile(0.95,
  sum by (le, service) (rate(http_server_requests_seconds_bucket[5m])))

# Saturation: CPU usage of containers vs their request
sum by (pod) (rate(container_cpu_usage_seconds_total{container!=""}[5m]))
  / sum by (pod) (kube_pod_container_resource_requests{resource="cpu"})
~~~

## Hosts

~~~promql
# CPU busy percent
100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100

# Memory available percent
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100

# Disk used percent
(1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}
   / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}) * 100

# Predict a full disk in 4 hours from the last 6 hours of data
predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}[6h], 4 * 3600) < 0
~~~

## Kubernetes

~~~promql
# Containers restarting
increase(kube_pod_container_status_restarts_total[30m]) > 3

# Pods not Ready
sum by (namespace, pod) (kube_pod_status_ready{condition="false"})

# Memory working set close to the limit
container_memory_working_set_bytes{container!=""}
  / on (namespace, pod, container) kube_pod_container_resource_limits{resource="memory"} > 0.9
~~~

## Things worth remembering

- `rate` works on counters. For gauges use the value directly, `avg_over_time` or `deriv`.
- Use a rate window of at least 4x the scrape interval.
- `absent(metric)` returns 1 when a metric has no series at all. Useful for "the exporter disappeared" alerts, because a plain `== 0` comparison never fires on a missing series.
- `topk(5, ...)` for a Top-N table. Use an instant query on table panels.
- `offset 1d` compares to the same time yesterday: `rate(x[5m]) / rate(x[5m] offset 1d)`.
- Time-of-day filters with `hour()` use UTC.
