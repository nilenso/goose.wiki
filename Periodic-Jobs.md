For jobs to be performed recurringly at a fixed interval, Goose provides Periodic Jobs aka Cron Jobs: [`perform-every`](https://cljdoc.org/d/com.nilenso/goose/0.4.0/api/goose.client#perform-every)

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

By default, Goose uses System timezone to determine next runtime based on the cron expression. Many-a-times, Goose workers might be running in a different timezone than application users. Periodic Jobs have a provision for `:timezone` so that cron expressions can be written in user's timezones without addition/subtraction of time.

```Clojure
;;; Acceptable timezone values
(java.time.ZoneId/getAvailableZoneIds)
```

## Limitations

- The most frequently a job can be scheduled with the crontab format is every minute.
  - If you want to run jobs more frequently, say every 20 seconds, you can do that via a *meta periodic job* that runs every minute & *schedules jobs* to run in 20, 40, 60 seconds
- If Goose workers are offline for a long time, Periodic Jobs due for execution for that duration will be skipped. When a worker comes back online, it will backfill only 1 Job, instead of n missed Jobs
  - Periodic Jobs must be resilient to skipped executions. We recommend keeping them cron-schedule agnostic. Instead of processing data for last 1 unit, it must handle *last n unprocessed units*
- Periodic Jobs args are static & defined at time of registration. They can be updated by re-registering
  - However, at runtime, the arguments will be static
  - To have `Dynamic Args` per execution, function must have logic to fetch them

## Usage
```Clojure
(ns periodic-jobs
  (:require [goose.client :as c]))

(let [name "my-periodic-job"
      cron-schedule "*/5 * * * *" ; Runs every 5 mins.
      timezone "US/Pacific" ; Defaults to System timezone if not mentioned.
      cron-opts {:cron-name     name
                 :cron-schedule cron-schedule
                 :timezone      timezone}]
  (c/perform-every client-opts cron-opts `my-recurring-fn :static "arg"))
```
---
**Previous: [[Batch Jobs]]** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
**Next: [Error Handling & Retries](https://github.com/nilenso/goose/wiki/Error-Handling-&-Retries)**