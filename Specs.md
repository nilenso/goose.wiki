Goose uses [Clojure Spec](https://clojure.org/guides/spec) to perform validations. It also documents expected input/output.

### Enabling Specs
- Instrumentation/Validation is turned off by default
- We/Clojure community strongly recommends enabling Specs in Development, Testing & Staging env
- When tested, Specs can be disabled in production to reduce validations overhead
  - **Job enqueue performance increases by 20% when specs are disabled**
- Goose exposes a single function to enable/disable Specs
```clojure
(ns my-ns
  (:require
    [goose.client :as c]
    [goose.specs :as specs]))

; Enabling Specs.
(specs/instrument)

(c/perform-async c/default-opts `incorrect-fn)
;=> Execution error - invalid arguments to goose.client/perform-async at (my_ns.clj:9).
;   my-ns/incorrect-fn - failed: resolve at: [:execute-fn-sym] spec: :goose.specs/fn-sym

; Disabling Specs.
(specs/unstrument)
```

### Viewing documentation
- Specs namespace must be loaded to view docs
```clojure
(use 'clojure.repl)
(doc goose.client/perform-async)
-------------------------
goose.client/perform-async
([opts execute-fn-sym & args])
  Enqueue a function for async execution.
  `execute-fn-sym` should be a fully-qualified function symbol.
  `args` are variadic. 
Spec
  args: (cat :opts :goose.specs/client-opts :execute-fn-sym :goose.specs/fn-sym :args (* :goose.specs/args-serializable?))
  ret: any?
```