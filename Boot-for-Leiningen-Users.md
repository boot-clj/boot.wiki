## Profiles

The equivalent of [Leiningen profiles][profiles] in boot are tasks that modify the environment and return `clojure.core/identity`, the no-op middleware.

For example, a task to add the `test` directory to the `:source-paths` when running tests, similar to the `test` profile in Leiningen: 

```clojure
(deftask testing
  "Profile setup for running tests."
  []
  (set-env! :source-paths #(conj % "test"))
  identity)
```

Profiles are "activated" simply by adding them to the pipeline, for example:

```
$ boot testing run-tests
```

This is equivalent to Lein's

```
$ lein with-profile testing run-tests
```

## Lein Pprint

The equivalent of `lein pprint` in boot is:

```
boot show -e
```

[profiles]: https://github.com/technomancy/leiningen/blob/master/doc/PROFILES.md