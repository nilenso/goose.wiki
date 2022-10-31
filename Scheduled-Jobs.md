### Scheduling a job
For jobs to be performed at a desired time, Goose provides 2 options:
- Absolute: `perform-at`
- Relative: `perform-in-sec`

### Adjusting Polling interval
- RabbitMQ has native support for scheduled message delivery & doesn't need a polling interval
- Redis needs to poll at regular intervals
  - The interval can be defined using `scheduler-polling-interval-sec` parameter of `redis/new-consumer`
  - To reduce load on Redis, Goose coordinates between multiple processes to only poll scheduled jobs once in an interval
  - All worker processes must be configured with same value of `scheduler-polling-interval-sec`
  - Different configs will result in higher variance of polling

### Nuances
- When a job is due for execution, both Redis/RabbitMQ schedulers enqueue a job, instead of executing it
  - A worker configured with job's queue should be running in order to execute the job
- Goose prioritises scheduled jobs above enqueued jobs
  - In case of a huge backlog on execution queue, Scheduled jobs will have better SLAs
  - This implies newly due jobs will be executed before if older jobs are still in the queue
- Scheduling a job in past will result in priority enqueue, followed by execution
- For Redis, moving a job from sorted set to execution queue is done within a transaction & is reliable

### Usage
```Clojure
(ns scheduled-jobs
  (:require [goose.client :as c]))

(let [instant (java.time.Instant/parse "2022-10-31T18:46:09.00Z")]
     (c/perform-at client-opts instant `my-fn :foo))

(c/perform-in-sec client-opts 300 `my-fn :foo)
```