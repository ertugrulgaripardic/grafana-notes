# grafana-notes

Notes on building dashboards with Grafana and Prometheus. Reference notes and examples, written while working on monitoring.

## Contents

| File | What's inside |
|---|---|
| [promql-cheatsheet.md](promql-cheatsheet.md) | PromQL patterns for rates, errors, latency, saturation |
| [example-dashboard.json](example-dashboard.json) | A small importable dashboard: request rate, error ratio, p95 latency |

## Dashboard design rules I follow

1. **One question per dashboard.** "Is this service healthy?" is a dashboard. "Everything about the platform" is not.
2. **Top row = the signals that tell you if users are hurt.** Traffic, errors, latency, saturation (the four golden signals). Details go below.
3. **Use variables.** `cluster`, `namespace`, `service` as dropdowns so one dashboard serves many services.
4. **Same units and colors everywhere.** Errors red, traffic blue. Set units (percent, seconds, bytes) on every panel.
5. **Thresholds on the panel.** A line at the alert threshold makes a graph readable at a glance.
6. **Write a description on each panel** that says what it measures and what a bad value means.

## Panel types and when to use them

| Panel | Use it for |
|---|---|
| Time series | Anything that changes over time (rates, latency, memory) |
| Stat | One current number with a threshold color (error ratio, up/down) |
| Gauge | A value with a clear maximum (disk usage in percent) |
| Table | Top-N lists, per-pod or per-instance snapshots (use "instant" queries) |
| Heatmap | Latency distribution from histogram buckets |

## Variables

Query variable for the namespace list:

~~~text
label_values(kube_pod_info, namespace)
~~~

Dependent variable for pods in the selected namespace:

~~~text
label_values(kube_pod_info{namespace="$namespace"}, pod)
~~~

Use `=~` with multi-value variables in queries: `{namespace=~"$namespace"}`.

## Alerting vs dashboards

A dashboard is for looking, an alert is for waking someone up. Alert on symptoms users feel (errors, latency, saturation), and use dashboards to find the cause.

## Common mistakes

- Using `rate()` with a window shorter than 4x the scrape interval: the graph gets gaps.
- Averaging percentiles across instances. Aggregate histogram buckets first, then use `histogram_quantile`.
- Graphing a counter directly. Counters only go up; use `rate()` or `increase()`.
- Too many panels. If nobody looks at it, remove it.

## Provisioning

Dashboards can live in Git as JSON and be loaded by a provisioning file, so changes are reviewed instead of clicked together. See the example dashboard in this repo.
