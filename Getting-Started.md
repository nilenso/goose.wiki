### System Requirements
- [Clojure v1.11+](https://clojure.org/guides/install_clojure)
- [RabbitMQ v3.9.0+](https://www.rabbitmq.com/download.html)
  - [Management Plugin](https://www.rabbitmq.com/management.html#getting-started)
  - [RabbitMQ Delayed Message Plugin](https://github.com/rabbitmq/rabbitmq-delayed-message-exchange)
- [Redis v6.2.0+](https://redis.io/docs/getting-started/installation/)

### Adding Goose as a dependency
[![Clojars Project](https://img.shields.io/clojars/v/com.nilenso/goose.svg?labelColor=283C67&color=729AD1&style=for-the-badge&logo=clojure&logoColor=fff)](https://clojars.org/com.nilenso/goose)

```Clojure
;;; Clojure CLI/deps.edn
com.nilenso/goose {:mvn/version "0.4.0"}

;;; Leiningen/Boot
[com.nilenso/goose "0.4.0"]
```

### Enqueuing a job
- Provide args to `perform-async` like you'd when calling `my-fn`
- Args must be [serializable by Nippy](https://github.com/ptaoussanis/nippy#deserializing)
  - Nippy serialization can be [extended to custom data types](https://github.com/nilenso/goose/wiki/Serializing-Custom-data-types)
```Clojure
(ns my-app
  (:require
    [goose.brokers.redis.broker :as redis]
    [goose.client :as c]))

(defn my-fn
  [arg1 arg2]
  (println "my-fn called with" arg1 arg2))

(let [redis-producer (redis/new-producer redis/default-opts)
      ;; Along with Redis, Goose supports RabbitMQ as well.
      client-opts (assoc c/default-opts :broker redis-producer)]
  ;; Supply a fully-qualified function symbol for enqueuing.
  ;; Args to perform-async are variadic.
  (c/perform-async client-opts `my-fn "foo" :bar)
  (c/perform-in-sec client-opts 900 `my-fn "foo" :bar))
```

### Dequeuing a job
```Clojure
(ns my-worker
  (:require
    [goose.brokers.redis.broker :as redis]
    [goose.worker :as w]))

;;; 'my-app' namespace should be resolvable by worker.
(let [redis-consumer (redis/new-consumer redis/default-opts)
      ;; Along with Redis, Goose supports RabbitMQ as well.
      worker-opts (assoc w/default-opts :broker redis-consumer)
      worker (w/start worker-opts)]
  ;; When shutting down worker...
  (w/stop worker))  ; Performs graceful shutsdown.
```

## Advanced Steps
Refer to relevant wikis for Broker Config, Worker Config, Scheduling a Job, Error Handling & Retries, Middleware [linked on the home page](https://github.com/nilenso/goose/wiki).

Goose Jobs can be [managed using API](https://github.com/nilenso/goose/wiki/API) as well.

---
**Previous: [[Basic Setup]]** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
**Next: [[Message Brokers]]**
