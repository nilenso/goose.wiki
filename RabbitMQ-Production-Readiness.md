We are firm believers in [Murphy's law](https://en.wikipedia.org/wiki/Murphy%27s_law). Here's a checklist to ensure your RabbitMQ runs flawlessly in production:

- [ ] Tune the RabbitMQ Broker `opts` carefully
  - Refer to all the settings in the [RabbitMQ Message Broker wiki](https://github.com/nilenso/goose/wiki/RabbitMQ)
  - In `:settings`, `:automatically-recover` is set to true by default. Never set it to false
  - Use a [RabbitMQ cluster](https://www.rabbitmq.com/clustering.html) for higher resiliency & reliability
  - When using cluster, replicate messages by using [quorum queues](https://cljdoc.org/d/com.nilenso/goose/0.4.0/api/goose.brokers.rmq.queue#quorum) via `:queue-type` config
    - Ensure if replication-factor isn't greater than number of nodes, else it'll be set to cluster size
  - When initializing Producer, configure the channel-count based on expected enqueue-rate
    - Goose defaults to 5 channels, if not configured
- [ ] Use multiple queues for different functions to improve CPU utilisation of nodes
  - A single RabbitMQ queue is [bounded to a single core](https://www.rabbitmq.com/queues.html#runtime-characteristics)
  - We don't recommend a different queue per function, just enough to utilise all CPUs & balance load amongst them
- [ ] When consuming messages, Goose uses [acknowledgement timeouts](https://www.rabbitmq.com/consumers.html#acknowledgement-timeout) to reliably execute a Job
  - If a Job continues running beyond the timeout, RabbitMQ redelivers the Job to a different thread for execution
  - Set acknowledgement timeout to *2x of p99 Job execution times* to avoid double executions
- [ ] Tune system parameters
  - [File limits](https://www.rabbitmq.com/install-debian.html#kernel-resource-limits)
  - [Disk space limits](https://www.rabbitmq.com/production-checklist.html#resource-limits-disk-space)
  - [Memory management](https://www.rabbitmq.com/production-checklist.html#resource-limits-ram)
  - Enable [TCP Keepalives](https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/overview.html). Guide on [how-to enable them](https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/usingkeepalive.html)
    - Some [proxies may terminate "idle" TCP connections](https://www.rabbitmq.com/heartbeats.html#tcp-proxies)
    - In `:settings`, set `:requested-heartbeat` timeout so client sends heartbeat at about 1/2 the interval
    - Alternatively, you can set heartbeat timeout on server side as well
- [ ] Use [RabbitMQ's Management Plugin](https://www.rabbitmq.com/management.html#getting-started)
- [ ] Refer to RabbitMQ's official [Production checklist](https://www.rabbitmq.com/production-checklist.html), [utilization](https://blog.rabbitmq.com/posts/2014/04/finding-bottlenecks-with-rabbitmq-3-3/#consumer-utilisation), [monitoring](https://www.rabbitmq.com/monitoring.html) & [planning for upgrades](https://www.rabbitmq.com/upgrade.html) guides once

---
**Previous: [[Production Readiness]]** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
**Next: [Redis Production Readiness](https://github.com/nilenso/goose/wiki/Redis-Production-Readiness)**