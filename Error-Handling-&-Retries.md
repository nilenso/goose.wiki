When a job raises an exception:
1. Error Handler is called
1. Job is scheduled for retry with backoff
1. Failed jobs can be executed from different queue
1. Death Handler is called when retries are exhausted
1. Upon death, Job is stored in dead-jobs

## Error Handlers
Since Goose jobs run in background, it is considered a good practice to integrate error services like Sentry, Honeybadger, etc. as error handlers. 

When enqueuing a job, error & death handlers can be configured using options:

- `:error-handler-fn-sym`: When a job has failed, and will be scheduled for execution
- `:death-handler-fn-sym`: When a job has exhausted retries and won't be executed again

Error handler should have arity of 3: `config`, `job` & `exception`.

### Honeybadger Usage
```clojure
(ns my-ns
  (:require [goose.client :as c]
            [goose.worker :as w]
            [honeybadger.core :as hb]))

(defn hb-error-handler
  [cfg job ex]
  (hb/notify cfg ex job))

; Add Honeybadger error handler.
(def client-opts
  (assoc-in c/default-opts
    [:retry-opts :error-handler-fn-sym] `hb-error-handler))
(c/perform-async client-opts `my-failing-fn :foo)

; Inject Honeybadger config in Worker.
(def hb-config
  {:api-key "d34db33f"
   :env     "development"})
(w/start (assoc w/default-opts :error-service-cfg hb-config))
```

### Sentry Usage
```clojure
(ns my-ns
  (:require [goose.client :as c]
            [goose.worker :as w]
            [sentry-clj.core :as sentry]))

; Ignore first arg as Sentry is pre-initialized.
(defn sentry-error-handler
  [_ job ex]
  (sentry/send-event
    {:message   (str "Job failed: " (:id job))
     :throwable ex}))

; Add Sentry as death handler.
(def client-opts
  (assoc-in c/default-opts
            [:retry-opts :death-handler-fn-sym] `sentry-error-handler))
(c/perform-async client-opts `my-failing-fn :foo)

; Init Sentry config.
(sentry/init! "https://public:private@sentry.io/1")
; No need to inject sentry config in worker.
(w/start w/default-opts)
```

## Different retry queue
To prevent main queue from getting clogged by failed jobs, a different queue can be configured using `:retry-queue` option.
```clojure
(ns my-ns
  (:require [goose.client :as c]
            [goose.worker :as w]))

(def my-retry-queue "my-retry-queue")

(def client-opts
  (assoc-in c/default-opts
            [:retry-opts :retry-queue] my-retry-queue))
(c/perform-async client-opts `my-failing-fn :foo)

(w/start (assoc w/default-opts
           :threads 10))
; A separate worker process must be dedicated to execute failed jobs.
(w/start (assoc w/default-opts
           :threads 2
           :queue my-retry-queue))
```

## Max Retries
By default, Goose retries a job 27 times; can be modified by `:max-retries` option.
```clojure
(def client-opts
  (assoc-in c/default-opts
            [:retry-opts :max-retries] 5))

; Retry options can be configured for scheduled jobs too.
(c/perform-in-sec client-opts 300 `my-failing-fn :foo)
```

## Retry backoff
Goose will retry failures with an exponential backoff using the formula `(retry_count ** 4) + 20 + (rand(20) * (retry_count + 1))` (i.e. , 28, 51, 66, 177, ... seconds). Goose will perform 27 retries over approximately 30 days. Assuming new code gets deployed & bug gets fixed within that time, the job will get automatically retried and successfully processed. After 27 times, Goose will move that job to the Dead Job queue, assuming that it will need manual intervention to work.

Retry delay can be modified using `:retry-delay-sec-fn-sym` option.

```clojure
(defn my-retry-delay
  [retry-count]
  (+ (* (rand-int 30) (inc retry-count))
     (reduce * (repeat 2 retry-count)))) ; retry-count^2

(def client-opts
  (assoc-in c/default-opts
            [:retry-opts :retry-delay-sec-fn-sym] `my-retry-delay))
(c/perform-async client-opts `my-failing-fn :foo)
```

## Disable dead-jobs
When retries are exhausted, Job won't be stored in dead-queue when `:skip-dead-queue` is set to true.

> Dead jobs can deleted or re-enqueued using [API](https://github.com/nilenso/goose/wiki/API)