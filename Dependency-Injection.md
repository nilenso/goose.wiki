# Managing Stateful Dependencies in Goose Jobs

When working with background jobs in Goose, a common requirement is providing stateful dependencies, such as database connections or caches, to your job functions. This document outlines the recommended and alternative patterns for dependency injection.

## Injection using Middlewares (Recommended)

We recommend using a custom middleware for passing dependencies to job functions. This approach maintains clear function signatures and avoids global state. The middleware intercepts a job before execution and appends or prepends the necessary dependency to the job function's argument list.

Consider a job that requires a database connection. You can create a middleware that adds the `db` connection as the first argument to the job.

```clj
(defn inject-db
  [db]
  (fn [next]
    (fn [opts job]
      (next opts (update job :args #(cons db %))))))

(defn init-worker [db & other-dependencies]
  (let [worker-opts (assoc w/default-opts
                           :broker     consumer
                           :middleware (comp ; top to bottom in first-in-last-out order.
                                        some-other-middleware
                                        (inject-db db))]
    (w/start worker-opts)))
```

The `inject-db` middleware takes a `db` connection and returns a function that modifies the job's arguments before the next middleware or the job itself is called. It prepends the `db` object to the existing arguments, ensuring other arguments are preserved.

When you enqueue a job, you do so without the dependency argument:

```clj
(defn my-task [db arg-1 arg-2]
  (do-something db arg-1 arg-2))

(client/perform-async `my-task arg-1 arg-2)
```

## Alternative Approaches

While middleware is the preferred pattern, there are other methods you might consider.

### Dynamic Bindings

An alternative is to use dynamic bindings to make the dependency available throughout the job execution.

```clj
(def ^:dynamic *database* nil)

(defn inject-db
  [db]
  (fn [next]
    (fn [opts job]
      (binding [*database* db]
        (next opts job)))))
```

With this middleware in place, your job function (`my-task`) can access the database connection through the `*database*` var without it being passed as an explicit argument. This can simplify the function signature, but relies on the convention of using dynamic vars.

### Global State (Use with Caution)

Another method is to set the dependency in a globally accessible `var` or `atom` when your application components initialise.

This approach **does not require a middleware**. However, it comes with significant drawbacks:

* **Breaks Encapsulation**: It allows any part of the application to access a component's internal state, violating the system's lifecycle and boundaries.
* **Testing Difficulties**: It can make testing more complex and lead to tightly coupled code.

This pattern is generally discouraged due to its potential to create an unmanageable and unpredictable state.