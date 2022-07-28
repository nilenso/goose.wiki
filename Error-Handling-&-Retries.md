When a job raises an exception during execution, it is treated as an error.

### Error Handlers
- honeybadger & sentry examples

### Different retry queue

### No of Retries

### Retry backoff
- make a table `(/ (reduce + (map default-retry-delay-sec (range 27))) 86400.0)`

### Disable dead-jobs

### Cleaning-up dead jobs
(refer to API)