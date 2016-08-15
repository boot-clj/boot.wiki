Boot is a Clojure build framework and ad-hoc Clojure script evaluator. Boot
provides a runtime environment that includes all of the tools needed to build
Clojure projects from scripts written in Clojure that run in the context of
the project.

## Core Concepts

- **Environments**
 - [[Boot environment|Boot-Environment]] — Boot's classpath configuration.
 - [[Java environment|Configuring-Boot]]
- [[Tasks]] — Boot's modular building blocks.
 - [[Built-ins|Built-in-Tasks]] &mdash; Documentation and usage examples.
 - [[Third-party|Community-Tasks]]
- [[Tasks Options|Task-Options-DSL]] — How to add command line options to tasks.
- [[Filesets]] — The immutable filesystem abstraction that tasks operate on.
- [[Target Directory]]
- [[Pods]] — Boot's classpath isolation mechanism.

## Documentation

- [[Configuring Boot|Configuring-Boot]] &mdash; Configuring Boot itself, and your Clojure project.
- [[Updating Boot|Keeping-Boot-Up-to-Date]] &mdash; Update boot, pin project to specific version of boot
- [[Setting Clojure version|Setting Clojure version]]
- [[JVM Options|JVM-Options]] &mdash; Faster startup, fix PermGen and heap space errors
- [[S3 Repositories|S3-Repositories]] &mdash; Fetch dependencies from a private S3 repo
- [[Scripts]] &mdash; Write self-contained, executable, shebang style scripts in Clojure
- [[Task Writer's Guide]] &mdash; Conventions and idioms for task writers
- [[Require inside Tasks|Run-time-requires-(within-task-definitions)]]
- [[Boot for Leiningen Users]] &mdash; How to do lein profiles, etc. in boot
- [[Boot in Leiningen Projects|Using Boot in a Leiningen Project]]>
- [[Repl reloading]] &mdash; How to easily reload modified sources with repl
- [[Repository Credentials and Deploying]] &mdash; Deploying artifacts with Boot and GPG setup.
- [[Securing Boot For Locked-Down Environments]] &mdash; Best practices guide.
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
- [[Blog Posts]]

## Editor, IDE, and tool integration

- [[For Emacs Users]]
- [[For Vim Users]] &mdash; Vim setup, connect to boot REPL, etc.
- [[For Cursive Users]]
- [[Emacs Cider REPL|Cider-REPL]] &mdash; Use Emacs Cider middleware with boot's `repl` task
- [[Emacs inf-clojure REPL|inf-clojure-REPL]] &mdash; Use inf-clojure with boot
- [[Light Table REPL|Light-Table-REPL]] &mdash; Use boot with [Light Table](http://lighttable.com/)
- [[Running Boot on CI systems]]
- [[Running Boot on Heroku]]
- [[Running Boot on Atom]] &mdash; use boot with [Atom](http://atom.io/)

### Development

- [[Windows-Development-Environment]]
- [[Running on Windows]]


[rc1]: https://github.com/boot-clj/boot/milestones/2.0.0-rc1
