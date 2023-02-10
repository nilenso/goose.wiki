We are firm believers in [Murphy's law](https://en.wikipedia.org/wiki/Murphy%27s_law). Here's a checklist to ensure your Redis runs flawlessly in production:

- [ ] Goose stores a Job in Redis until it is successfully processed by using `BRPOPLPUSH`/`BLMOVE` command
  - Abrupt worker crash will not cause data to be lost
  - In-progress Jobs during a crash are called Orphan Jobs
  - Orphan Jobs will be recovered & retried within `max(60 sec, :graceful-shutdown-sec) + 1 min`
  - You need not configure anything for this
- [ ] Goose is designed as a reliable job processor. However, Redis being an in-memory cache, unexpected restarts can cause data loss
  - Based on the nature of Jobs, choose Redis architecture based from following options:
- [ ] Set `maxmemory-policy noeviction` in redis.conf so Redis doesn't drop any jobs silently



| Redis Storage<br>Strategy | Trade-Off   |
| --------------------------- | ----------- |
| No persistence<br>(Single Node) | No Data durability.<br>High performance. |
| [Snapshotting](https://redis.com/ebook/part-2-core-concepts/chapter-4-keeping-data-safe-and-ensuring-performance/4-1-persistence-options/4-1-1-persisting-to-disk-with-snapshots/)<br>(Single Node) | Partial Data durability.<br>Medium performance. |
| [AOF Persistence](https://redis.com/ebook/part-2-core-concepts/chapter-4-keeping-data-safe-and-ensuring-performance/4-1-persistence-options/4-1-2-append-only-file-persistence/)<br>(Single Node) | High Data durability.<br>Low performance. |
| [Redis Sentinel](https://redis.io/docs/management/sentinel/)<br>(Multi Node) | High availability.<br>Partial Data durability.<br>**Preferable to Redis Cluster.** |
| [Redis Cluster](https://redis.io/docs/reference/cluster-spec)<br>(Multi Node) | High availability & Data durability.<br>Not recommended because of<br>frequently changing data. |
| [Twemproxy](https://github.com/twitter/twemproxy) | Incompatible because it [doesn't<br>support blocking commands](https://github.com/twitter/twemproxy/issues/519). |

---
**Previous: [RabbitMQ Production Readiness](https://github.com/nilenso/goose/wiki/RabbitMQ-Production-Readiness)** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
**Next: [[Troubleshooting]]**