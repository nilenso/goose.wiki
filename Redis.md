> **NOTE**: Minimum version is 6.2.0, because multiple commands are deprecated post that.

Redis Message Broker supports all the features of Goose.

Redis connection opts need `:url` & `:pool-opts`.

### URL
[Reference for URL Syntax](https://github.com/lettuce-io/lettuce-core/wiki/Redis-URI-and-connection-details#uri-syntax)

### Pool Opts
Pool Opts can be `:none`, a map of [Jedis pool configs](https://github.com/redis/jedis/blob/master/src/main/java/redis/clients/jedis/JedisPoolConfig.java), or satisfy [IConnectionPool protocol of Carmine](https://github.com/ptaoussanis/carmine/blob/1ee878122f4ce5385ceaeb6b45935be68c93c68e/src/taoensso/carmine/connections.clj#L55)

### Usage
```Clojure
(ns redis-broker
  (:require
    [goose.brokers.redis.broker :as redis]
    [goose.client :as c]
    [goose.worker :as w]))

(let [url "redis://username:password@my-redis.host:6379"
      pool-opts {:max-total-per-key 10
                 :max-idle-per-key  10
                 :min-idle-per-key  2}
      conn-opts {:url url :pool-opts pool-opts}
      redis-producer (redis/new-producer conn-opts)
      
      scheduler-polling-interval-sec 15
      redis-consumer (redis/new-consumer conn-opts scheduler-polling-interval-sec)

      ;; Use client/worker opts for enqueuing/dequeuing jobs.
      client-opts (assoc c/default-opts :broker redis-producer)
      worker-opts (assoc w/default-opts :broker redis-consumer)])
```
---
**Previous: [[RabbitMQ]]** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
**Next: [[Guide to Message Broker Integration]]**