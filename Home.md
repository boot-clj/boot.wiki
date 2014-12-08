Boot is a Clojure build framework and ad-hoc Clojure script evaluator. Boot
provides a runtime environment that includes all of the tools needed to build
Clojure projects from scripts written in Clojure that run in the context of
the project.

## Core Concepts

> **Note:** These documents describe features that have not yet been merged
> with the master branch. They are part of the [<samp>2.0.0-rc1</samp>][rc1]
> release.

- [[Environment|Boot-Environment]] – Boot's classpath configuration.
- [[Tasks]] – Boot's modular building blocks.
- [[Tasks Options|Task-Options-DSL]] — How to add command line options to tasks.
- [[Filesets]] – The immutable filesystem abstraction that tasks operate on.
- [[Pods]] – Boot's classpath isolation mechanism.

## Documentation

- [[Updating Boot|Keeping-Boot-Up-to-Date]] — Update boot, pin project to specific version of boot
- [[JVM Options|JVM-Options]] — Faster startup, fix PermGen and heap space errors
- [[S3 Repositories|S3-Repositories]] — Fetch dependencies from a private S3 repo

## Editor, IDE, and tool integration

- [[Emacs Cider REPL|Cider-REPL]] — Use Emacs Cider middleware with boot's `repl` task
- [[Light Table InstaREPL|Light-Table-InstaREPL]] — Use boot with [Light Table](http://lighttable.com/)

[rc1]: https://github.com/boot-clj/boot/milestones/2.0.0-rc1
