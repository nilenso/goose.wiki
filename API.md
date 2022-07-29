Goose exposes an API to manage Enqueued, Scheduled & Dead Jobs. The API is in the form of functions.

> **Note**: API is meant to be used manually & under supervision. Some operations are not scalable and should not be used in an automated fashion as part of an unmonitored script.

## Enqueued Jobs
- List all Queues
- Size of a Queue
- Find a Job by ID
- Find Job/s by pattern
- Prioritize execution of a Job
- Delete a Job
- Delete all Jobs in a Queue

## Scheduled Jobs
- Size of Scheduled Jobs
- Find a Scheduled Job by ID
- Find Scheduled  Job/s by pattern
- Execute a Scheduled Job now
  - By enqueuing it to front of queue
- Delete a Scheduled Job
- Delete all Scheduled Jobs

## Dead Jobs
- Size of Dead Jobs
- Find a Dead Job by ID
- Find Dead Job/s by pattern
- Re-enqueue a Dead Job for Execution
- Delete a Dead Job
- Delete Dead Jobs older than a certain time
- Delete all Dead Jobs

## Usage
```clojure
(ns my-ns
  (:require
    [goose.brokers.redis.client :as redis-client]
    [goose.api.dead-jobs :as dead-jobs]
    [goose.api.enqueued-jobs :as enqueued-jobs]
    [goose.api.scheduled-jobs :as scheduled-jobs]))

(def broker-opts redis-client/default-opts)

(enqueued-jobs/list-all-queues broker-opts)
;=> ("queue-1" "queue-2")

(enqueued-jobs/size broker-opts "queue-1")
(scheduled-jobs/size broker-opts)
(dead-jobs/size broker-opts)
;=> 9

(enqueued-jobs/find-by-id broker-opts "queue-2" "092b5257-6a18-4048-b601-a88f16a13f87")
(scheduled-jobs/find-by-id broker-opts "6f606a70-667d-4401-a171-845e0c971b7e")
(dead-jobs/find-by-id broker-opts "946f9d97-b276-4a65-844f-662050d71f32")
;=> {... map of job ...}

; Find scheduled-jobs of function "my-scheduled-job"
(defn pattern-match? [job]
  (= (:execute-fn-sym job) 'my-app/my-scheduled-fn))
(def limit 10)
(scheduled-jobs/find-by-pattern broker-opts pattern-match? limit)
;=> ({...} Sequence of Jobs {...})

(enqueued-jobs-jobs/prioritise-execution broker-opts job-1)
(scheduled-jobs/prioritise-execution broker-opts job-2)
(dead-jobs/re-enqueue-for-execution broker-opts job-3)
;=> [["OK" "QUEUED" "QUEUED"] [1 1]]

(enqueued-jobs/delete broker-opts job-1)
(scheduled-jobs/delete-all broker-opts)
;=> true/false

; NOTE: Epoch is in milliseconds
(dead-jobs/delete-older-than broker-opts 1659090656000)
;=> true/false
```