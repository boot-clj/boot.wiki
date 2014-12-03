Boot is a Clojure build framework and ad-hoc Clojure script evaluator. Boot provides a runtime environment that includes all of the tools needed to build Clojure projects from scripts written in Clojure that run in the context of the project.

## Core Concepts

> **Note:** These documents describe features that have not yet been merged
> with the master branch. They are part of the [<samp>2.0.0-rc1</samp>][rc1] release.

- [[Environment|Boot-Environment]] – Boot's classpath configuration.
- [[Tasks]] ([rc1]) – Boot's modular building blocks.
- [[Tasks Options|Task-Options-DSL]] — How to add command line options to tasks.
- [[Filesets]] ([rc1]) – The immutable filesystem abstraction that tasks operate on.
- [[Pods]] ([rc1]) – Boot's classpath isolation mechanism.

## Documentation

- [[Updating Boot|Keeping-Boot-Up-to-Date]] — Updating boot, pinning projects to specific versions of boot
- [[JVM Options|JVM-Options]] — Optimize Startup, Fix PermGen Errors, Increase Heap Space
- [[Cider REPL|Cider-REPL]] — How to get Cider middleware into boot's `repl` task
- [[S3 Repositories|S3-Repositories]] — How to get dependencies from a private S3 Repository

[rc1]: https://github.com/boot-clj/boot/milestones/2.0.0-rc1
