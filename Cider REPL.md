For the Cider middleware you need to add `cider/cider-nrepl`, `org.clojure/tools.nrepl` as dependencies.
Usually `org.clojure/tools.nrepl` should be loaded with `cider/cider-nrepl` but that's not working for some reason.

```clojure
(set-env!
  :dependencies '[[org.clojure/clojure       "1.6.0"      :scope "provided"]
                  [boot/core                 "2.0.0-pre9" :scope "provided"]
                  [cider/cider-nrepl         "0.7.0"]
                  [org.clojure/tools.nrepl   "0.2.6"]])
```

Make sure you require the stuff:

```clojure
(require '[cider.nrepl :refer [cider-middleware]])
```

After that you can add a new REPL task that contains the relevant `cider-middleware`.

```clojure
(deftask cider-repl
   ""
   []
   (repl :middleware (map resolve cider-middleware)))
```