Goose is designed as a reliable job processor. However, Redis being an in-memory cache, undesired restart can cause all data to be lost. For production env, we recommend 3 options. Each have trade-offs in terms of cost & performance, so make a decision based on nature of job data.

| Redis Storage <br> Strategy | Trade-Off   |
| --------------------------- | ----------- |
| [Redis Cluster](https://redis.io/docs/reference/cluster-spec) | High-cost |
| [Snapshotting](https://redis.com/ebook/part-2-core-concepts/chapter-4-keeping-data-safe-and-ensuring-performance/4-1-persistence-options/4-1-1-persisting-to-disk-with-snapshots/) | Partial Data durability<br>Partial performance penalty |
| [AOF Persistence](https://redis.com/ebook/part-2-core-concepts/chapter-4-keeping-data-safe-and-ensuring-performance/4-1-persistence-options/4-1-2-append-only-file-persistence/) | High Data durability<br>High performance penalty |