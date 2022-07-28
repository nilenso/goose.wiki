Redis Broker Config can have 3 keys: `:type`, `:url` & `:pool-opts`.

### Type
`:type` helps Goose differentiate between different brokers. `goose.defaults/redis` defines Broker type Redis.

### URL
URL consists of:

- `protocol` (redis, rediss, redis-socket, redis-sentinel, etc.)
- `username:password`
- `hostname & port`

### Pool Opts
Pool Opts can be `:none`, a map of [Jedis pool configs](https://github.com/redis/jedis/blob/master/src/main/java/redis/clients/jedis/JedisPoolConfig.java), or satisfy [IConnectionPool protocol of Carmine](https://github.com/ptaoussanis/carmine/blob/1ee878122f4ce5385ceaeb6b45935be68c93c68e/src/taoensso/carmine/connections.clj#L55)

### Usage
```clojure
(ns goose.my-ns
  (:require
    [goose.client :as c]
    [goose.defaults :as d]
    [goose.worker :as w]))

(def redis-opts
  {:type      d/redis
   :url       "rediss://username:password@my-redis-host:6379"
   :pool-opts {:max-total-per-key 10
               :min-idle-per-key  5}})

(def client-opts (assoc c/default-opts :broker-opts redis-opts))
(c/perform-async client-opts `my-fn :foo)

(def worker-opts (assoc w/default-opts :broker-opts redis-opts))
(w/stop worker-opts)
```