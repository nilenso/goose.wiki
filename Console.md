Goose Console is a web interface that provides visual representation and control over its job management features.

Currently console supports view of job stats (in homepage) and tweaking enqueued jobs for both brokers. 



![Image of Console homepage for Redis broker](https://github.com/nilenso/goose/assets/36623306/94c609db-2156-481e-bdf7-5a724e29f8c3)

## Console-opts:

- `route-prefix` (string):
    - It specifies the base url path to be used for matching and handling console routes.
    - This base path will be prepended to all console route paths handled by the app-handler function
    - It should not include a trailing slash at the end
    - Example: `route-prefix`  set to `"/console"`, the enqueued endpoint will be accessible at path `/console/enqueued`
- `broker` (map):
    - The Goose broker implementation, either for Redis or RabbitMQ.
    - Example: (redis/new-producer redis/default-opts)
- `app-name` (string):
    - Name of the application using Goose to be displayed in Navbar of UI.
    - Example: "Goose client"


## Usage:

```clojure

(ns client
  (:require
    [compojure.core :refer [context defroutes]]
    [compojure.route :as route]
    [goose.brokers.redis.broker :as redis]
    [goose.console :as console]

    [ring.adapter.jetty :as jetty]))

(defonce server (atom nil))

(def redis-producer (redis/new-producer redis/default-opts))

(defroutes goose-routes
           (context "/goose" []
                    (partial console/app-handler {:broker       redis-producer
                                                  :app-name     "Goose's client"
                                                  :route-prefix "/goose"}))
           (route/not-found "<h1>Page not found </h1>"))

(defn start-server []
  (reset! server (jetty/run-jetty goose-routes {:port  3000
                                                :join? false})))

(defn stop-server []
  (when-let [s @server]
    (.stop s)
    (println s "Stopped")))
```

---
**Previous: [[API]]** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
**Next: [[Specs]]**