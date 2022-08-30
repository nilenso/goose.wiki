StatsD is enabled by default & emits metrics to `localhost:8125`. To configure it further:
- StatsD could be disabled by setting `:enabled?` to `false`
- `:host`, `:port`, `:sample-rate` & `:tags` could also be configured

```clojure
(ns my-worker
  (:require [goose.statsd :as statsd]))

(def my-statsd-opts
  (assoc statsd/default-opts
    :sample-rate 0.5
    :tags {:app "my-app"}))
(def worker-opts (assoc w/default-opts :statsd-opts my-statsd-opts))

(let [worker (w/start worker-opts)]
  ; ... listen for SIGINT or SIGTERM ...
  (w/stop worker)
  (shutdown-agents))
```

> **Note:** Goose uses [clj-statsd](https://github.com/pyr/clj-statsd), which uses agents internally. Post stopping a worker, `(shutdown-agents)` must be called in order to exit the program.

### Goose Metrics
| Metric                       | Type   | Description |
| ---------------------------- | ------ | --- |
| goose.enqueued.my_queue.size | gauge  | Count of jobs in `my-queue` |
| goose.total_enqueued.size    | gauge  | Total count of all jobs |
| goose.scheduled_queue.size   | gauge  | Count of scheduled jobs |
| goose.dead_queue.size        | gauge  | Count of dead jobs |
| goose.jobs.processed         | count  | Count of processed jobs |
| goose.jobs.success           | count  | Count of successful jobs |
| goose.jobs.failure           | count  | Count of failed jobs |
| goose.jobs.recovered         | count  | Count of orphan jobs which were recovered |
| goose.execution.latency      | timing | Latency(in ms) between enqueue -> start of execution |
| goose.scheduled.latency      | timing | Latency(in ms) between theoretical schedule time -> start execution |
| goose.retry.latency          | timing | Latency(in ms) between theoretical retry time -> start of execution |
| goose.job.execution_time     | timing | Time taken to execute a job(in ms) |


### Support for Prometheus
Users of Prometheus can use [statsd-exporter](https://github.com/prometheus/statsd_exporter) to ingest Goose metrics.