
* Environment
  * Renamed `:src-paths` &rarr; `:source-paths`
  * Renamed `:rsc-paths` &rarr; `:resource-paths`
  * Renamed `:tgt-path` &rarr; `:target-path`
  * Added `:asset-paths`
* Task Options DSL
  * Renamed `any` type to `edn`
* Task Options
  * The `task-options!` macro now takes maps of options, not vectors
* Pods API
  * Renamed `eval-in` &rarr; `with-eval-in`
  * Renamed `call-in` &rarr; `with-call-in`
  * Both `with-eval-in` and `with-call-in` now take templates as their body
    expressions (see [brandonbloom/backtick])
  * The `pod-pool` function takes different arguments
* Tasks
  * Task handlers now take a [[fileset|Filesets]] object as argument
  * The `with-pre-wrap` macro binds the fileset and expects the body to
    evaluate to a fileset
  * The `with-post-wrap` macro binds the fileset and evaluates the body only
    for side effects

[brandonbloom/backtick]: https://github.com/brandonbloom/backtick
