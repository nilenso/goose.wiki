### System Requirements
- Clojure >= 1.11.0
- Redis >= 2.0.0

### Adding Goose as a dependency
> Clojure CLI/deps.edn
```clojure
com.nilenso/goose {:mvn/version "0.1"}
```
> Leiningen/Boot
```clojure
[com.nilenso/goose "0.1"]
```

### Enqueuing a job
- Provide args to `perform-async` like you'd when calling `my-fn`
- Goose supports args which are [serializable by Nippy](https://github.com/ptaoussanis/nippy#deserializing)
```clojure
(ns my-app
  (:require [goose.client :as c]))

; Supply a fully-qualified function symbol for enqueuing.
; Args to perform-async are variadic.
(defn my-fn
  [arg1 arg2]
  (println "my-fn called with" arg1 arg2))

(c/perform-async c/default-opts `my-fn "foo" :bar)
```

### Dequeuing a job
```clojure
(ns my-worker
  (:require [goose.worker :as w]))

; my-app namespace should be resolvable.
(let [worker (w/start w/default-opts)]
  ; ... listen for SIGINT or SIGTERM ...
  (w/stop worker))
```

## Advanced Steps
Refer to relevant wikis for Broker Config, Worker Config, Scheduling a Job, Error Handling & Retries, Middleware [linked on the home page](https://github.com/nilenso/goose/wiki).

Goose Jobs can be [managed using API](https://github.com/nilenso/goose/wiki/API) as well.
