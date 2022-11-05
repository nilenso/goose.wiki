- [ ] Here's a checklist
- [ ] Another one

### Idempotency
All jobs should be written in an idempotent manner, so that multiple executions are safe.

### Order of Execution

Because of multiple worker processes & variable job processing times, it cannot be guaranteed jobs will be executed in the order they were enqueued.

To achieve ordered execution, one can apply a hack of singular worker process with 1 thread. However, a job failure might lead to in-ordered executions.

### Side-effects
If custom functions like `:retry-delay-sec-fn-sym` are injected, they should only serve intended purpose & be void of side-effects.