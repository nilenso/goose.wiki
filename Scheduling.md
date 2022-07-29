### Scheduling a job
For jobs to be performed in future, Goose provides 2 options:
- Absolute: `perform-at`
- Relative: `perform-in-sec`

### Adjusting Polling interval
By default, Goose polls for scheduled jobs every 5 seconds. To modify this interval, use `:scheduler-polling-interval-sec` option.
- To reduce load on Redis, Goose coordinates between multiple processes to only poll scheduled jobs once in an interval
  - All worker processes must be configured with same value of `:scheduler-polling-interval-sec`
  - Different configs will result in higher variance

### Nuances
- When a job is due for execution, Scheduler enqueues a job instead of executing it
  - A worker configured with job's queue should be running in order to execute the job
- Goose prioritises scheduled jobs above enqueued jobs
  - In case of a huge backlog on execution queue, Scheduled jobs will have better SLAs
  - This implies newly due jobs will be executed before if older jobs are still in the queue
- Scheduling a job in past will result in immediate execution
- Moving a job from sorted set to execution queue is reliable
  - Goose performs this inside a transaction

### Usage
```clojure
(ns my-ns
  (:require [goose.client :as c]))

(def five-mins-from-now
  (java.time.Instant/ofEpochMilli
    (+ 300000 (System/currentTimeMillis))))
(c/perform-at c/default-opts five-mins-from-now `my-fn :foo)

(c/perform-in-sec c/default-opts 300 `my-fn :foo)
```