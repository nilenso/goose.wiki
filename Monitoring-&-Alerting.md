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
| Metric                   | Type   | Description |
| ------------------------ | ------ | --- |
| enqueued.\<my-queue\>.size | gauge  | Count of jobs in `my-queue` |
| total_enqueued.size      | gauge  | Total count of all jobs |
| scheduled_queue.size     | gauge  | Count of scheduled jobs |
| periodic_jobs.size       | gauge  | Count of cron jobs |
| dead_queue.size          | gauge  | Count of dead jobs |
| jobs.processed           | count  | Count of processed jobs |
| jobs.succeeded           | count  | Count of successful jobs |
| jobs.failed              | count  | Count of failed jobs |
| jobs.recovered           | count  | Count of orphan jobs which were recovered |
| execution.latency        | timing | Latency(in ms) between enqueue -> start of execution |
| scheduled.latency        | timing | Latency(in ms) between theoretical schedule time -> start execution |
| cron_scheduled.latency   | timing | Latency(in ms) between theoretical schedule time -> start execution |
| retry.latency            | timing | Latency(in ms) between theoretical retry time -> start of execution |
| job.execution_time       | timing | Time taken to execute a job(in ms) |

### Support for Prometheus & other Metrics Backend
Users can inject their custom Metrics Backend by following [this guide](https://github.com/nilenso/goose/wiki/Guide-to-Custom-Metrics-Backend).