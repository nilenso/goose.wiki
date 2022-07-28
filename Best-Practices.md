### Idempotency
All jobs should be written in an idempotent manner, so that multiple executions are safe.

### Order of Execution

Because of multiple worker processes & variable job processing times, it cannot be guaranteed jobs will be executed in the order they were enqueued.

To achieve ordered execution, one can apply a hack of singular worker process with 1 thread. However, a job failure might lead to in-ordered executions.

### Side-effects
If custom functions like `:retry-delay-sec-fn-sym` are injected, they should only serve intended purpose & be void of side-effects.

### Redis
Goose is designed as a reliable job processor. However, Redis being an in-memory cache, undesired restart can cause all data to be lost. For production env, we recommend 3 options. Each have trade-offs in terms of cost & performance, so make a decision based on type of jobs.

| Redis Storage <br> Strategy | Trade-Off   |
| --------------------------- | ----------- |
| [Redis Cluster](https://redis.io/docs/reference/cluster-spec) | High-cost |
| [Snapshotting](https://redis.com/ebook/part-2-core-concepts/chapter-4-keeping-data-safe-and-ensuring-performance/4-1-persistence-options/4-1-1-persisting-to-disk-with-snapshots/) | Partial Data durability<br>Partial performance penalty |
| [AOF Persistence](https://redis.com/ebook/part-2-core-concepts/chapter-4-keeping-data-safe-and-ensuring-performance/4-1-persistence-options/4-1-2-append-only-file-persistence/) | High Data durability<br>High performance penalty |