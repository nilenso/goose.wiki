For jobs to be performed recurringly at a fixed interval, Goose provides Periodic Jobs aka Cron Jobs: [`perform-every`](https://cljdoc.org/d/com.nilenso/goose/0.3.0/api/goose.client#perform-every)

## Difference between Periodic & one-off Jobs

Periodic Job is different from Async/Scheduled jobs in following ways:
<table>
<tr>
  <th width="50%"><code>perform-every</code></th>
  <th width="50%"><code>perform-async</code>,<code>perform-at</code>,<code>perform-in-sec</code></th>
</tr>

<tr>
<td> Recommended to call during app start-up </td>
<td> Typically called as part of an API </td>
</tr>

<tr>
<td> Registers a Cron-Entry. A Job gets created when <code>cron-schedule</code> is due </td>
<td> Creates/Schedules a Job for execution </td>
</tr>

<tr>
<td> Uniquely identified by String: <code>cron-name</code> </td>
<td> Uniquely identified by UUID: <code>id</code> </td>
</tr>

<tr>
<td> Idempotent. Multiple app-servers may call it with the same effect </td>
<td> Not idempotent </td>
</tr>

<tr>
<td> <code>args</code>/<code>cron-schedule</code> can be updated by calling <code>perform-every</code> with same <code>cron-name</code> </td>
<td> <code>args</code>/<code>schedule</code> cannot be updated </td>
</tr>
</table>

Once a Periodic Job is due for execution, it is enqueued & executed. In case of a failure, a Periodic Job is retried like any normal Job. That means, there might be of more than 1 Periodic Jobs running at same time with same args if *delayed retry-time* coincides with *cron-schedule time*. You can configure either the function logic or [`:retry-opts`](https://github.com/nilenso/goose/wiki/Error-Handling-&-Retries) to avoid this scenario.

## Timezone


## Limitations

- Backfilling

## Usage