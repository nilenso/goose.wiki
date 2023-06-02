Goose natively supports StatsD Metrics Backend. Users might be using a different backend like Prometheus, metrics.clojure, etc. We've provided an option to integrate a custom metric backend.

As a start, refer to the implementation of [StatsD](https://github.com/nilenso/goose/blob/main/src/goose/metrics/statsd.clj).

Go through these steps to implement a Metric Backend plugin:
- Implement all functions of [Metrics Protocol](https://github.com/nilenso/goose/blob/0.3.0/src/goose/metrics.clj#L27)
- `enabled?` returns `Truthy` if metrics are enabled, `Falsy` otherwise
- `gauge`, `increment` & `timing` functions correspond to standard data types of metrics
  - They take a `key`, `value in the context of the data type` & `a map of tags`
  - Publish metrics to your backend or store it in-memory for scraping by metrics server
---
**Previous: [Monitoring & Alerting](https://github.com/nilenso/goose/wiki/Monitoring-&-Alerting)** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
**Next: [[Middlewares]]**