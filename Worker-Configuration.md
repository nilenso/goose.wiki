### Concurrency & Parallelism
Goose uses Java thread-pools to parallelise job executions. The thread-count can be managed using `:threads` option.

### Graceful Shutdown
By default, Goose waits upto 30 seconds for in-progress jobs to execute & then shuts down. This period can be modified by using `:graceful-shutdown-sec` option.

Refer to relevant wikis for Worker queue, Scheduler config, Monitoring & Statsd Metrics [linked on the home page](https://github.com/nilenso/goose/wiki).

### Usage
```clojure
(ns my-ns
  (:require [goose.worker :as w]))

(def worker-opts
  (assoc w/default-opts
    :threads 10
    :graceful-shutdown-sec 60))
```