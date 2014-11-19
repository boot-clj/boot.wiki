When using [Cider](https://github.com/clojure-emacs/cider) you want your REPL to use either Cider's handler or at least it's middleware so stack traces in Emacs are nicely formatted etc. Here's how to do it:

### Cider Handler (Recommended)

Before trying this make sure you update boot using `boot -u`.

```clojure
(deftask cider-repl
   "Start a REPL using cider.nrepl/cider-nrepl-handler as handler."
   []
   (set-env! :dependencies #(conj % '[cider/cider-nrepl "0.8.0-SNAPSHOT"]))
   (repl :handler 'cider.nrepl/cider-nrepl-handler))
```

To have this task available in all projects you can put the above into your `~/.profile.boot`.

### Cider Middleware

For the Cider middleware you need to add `cider/cider-nrepl`, `org.clojure/tools.nrepl` as dependencies.
Usually `org.clojure/tools.nrepl` should be loaded with `cider/cider-nrepl` but that's not working for some reason.

```clojure
(set-env!
  :dependencies '[[org.clojure/clojure       "1.6.0"      :scope "provided"]
                  [boot/core                 "2.0.0-pre9" :scope "provided"]
                  [cider/cider-nrepl         "0.7.0"]
                  [org.clojure/tools.nrepl   "0.2.6"]])
```

Now you can require `cider.nrepl` and supply the needed middleware to the REPL task.

```clojure
(require '[cider.nrepl :refer [cider-middleware]])

(deftask cider-repl
   "Start a REPL with cider.nrepl/cider-middleware supplied as middleware."
   []
   (repl :middleware (map resolve cider-middleware)))
```