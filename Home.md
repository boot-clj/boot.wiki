Boot is a Clojure build framework and ad-hoc Clojure script evaluator. Boot
provides a runtime environment that includes all of the tools needed to build
Clojure projects from scripts written in Clojure that run in the context of
the project.

## Core Concepts

- **Environments**
 - [[Boot environment|Boot-Environment]] — Boot's classpath configuration.
 - [[Java environement|Configuring-Boot]]
- [[Tasks]] — Boot's modular building blocks.
 - [[Built-ins|Built-in-Tasks]] &mdash; Documentation and usage examples.
 - [[Third-party|Community-Tasks]]
- [[Tasks Options|Task-Options-DSL]] — How to add command line options to tasks.
- [[Filesets]] — The immutable filesystem abstraction that tasks operate on.
- [[Pods]] — Boot's classpath isolation mechanism.

## Documentation

- [[Configuring Boot|Configuring-Boot]] &mdash; Configuring Boot itself, and your Clojure project.
- [[Updating Boot|Keeping-Boot-Up-to-Date]] &mdash; Update boot, pin project to specific version of boot
- [[JVM Options|JVM-Options]] &mdash; Faster startup, fix PermGen and heap space errors
- [[S3 Repositories|S3-Repositories]] &mdash; Fetch dependencies from a private S3 repo
- [[Scripts]] &mdash; Write self-contained, executable, shebang style scripts in Clojure
- [[Task Writer's Guide]] &mdash; Conventions and idioms for task writers
- [[Boot for Leiningen Users]] &mdash; How to do lein profiles, etc. in boot
- [[Repl reloading]] &mdash; How to easily reload modified sources with repl
- [[Repository Credentials and Deploying]] &mdash; Deploying artifacts with Boot and GPG setup.
- [[Snippets]]
- [[Troubleshooting|Boot Troubleshooting]]
- [[FAQ]]
- [[API Docs|https://github.com/boot-clj/boot/tree/master/doc]]
 - [[Core|https://github.com/boot-clj/boot/blob/master/doc/boot.core.md]]
 - [[Pod|https://github.com/boot-clj/boot/blob/master/doc/boot.pod.md]]
 - [[Util|https://github.com/boot-clj/boot/blob/master/doc/boot.util.md]]


### Community

- [[Community Tasks|Community-Tasks]]
- [[Community Projects|Community-Projects]]
- [[Blog Posts|Blog-Posts]]

## Editor, IDE, and tool integration

- [[For Vim Users]] &mdash; Vim setup, connect to boot REPL, etc.
- [[Emacs Cider REPL|Cider-REPL]] &mdash; Use Emacs Cider middleware with boot's `repl` task
- [[Emacs inf-clojure REPL|inf-clojure-REPL]] &mdash; Use inf-clojure with boot
- [[Light Table REPL|Light-Table-REPL]] &mdash; Use boot with [Light Table](http://lighttable.com/)

## Operating System Specific Guides

- [[Using Boot on Windows]]

[rc1]: https://github.com/boot-clj/boot/milestones/2.0.0-rc1
