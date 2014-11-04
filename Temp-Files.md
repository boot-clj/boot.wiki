Build workflows necessarily involve the filesystem because it's not practical to send file contents around in memory as function arguments.  Complex `project.clj` files typically name numerous places on disk where plugins should either emit or expect files for various purposes.

Unfortunately, because the places on disk are global to the build process and are possibly shared by independent destructive processes, configuring builds this way is brittle.  Non-determinism rules, and frequently the only recourse is the disruptive `lein clean`.

To aid in task composition, and to alleviate the difficulty inherent in coordinating globally addressable places, boot supplies four functions for obtaining directories on the filesystem managed by boot.  Task authors and consumers can use these functions to obtain directories instead of naming their own directly.  This makes it easier for tasks to implement file-related functionality in ways that will compose hygienically with other tasks.  There is no `boot clean`.

Each "factory function" boot supplies for obtaining a managed directory returns a directory with a different set of affordances.  Possible affordances of managed directories are:

* **classpath?** - `mksrcdir!`, `mkrscdir!`, and `mktgtdir!` will return directories that will be added do the JVM's classpath.
* **sync'd?** - The contents of these directories will end up in the final set of artifacts (these will be in the output directory after the build or included in jar files or other packaging)
* **scoped?** - The contents of these directories will be deleted prior to each build cycle. This ensures that tasks only see the intermediate files created by tasks that are before them in the pipeline.

| description   | factory fn  | input         | output          | scoped  | restored  |
|---------------|-------------|:-------------:|:---------------:|:-------:|:---------:|
| source dirs   | `mksrcdir!` | ✔︎             | ✘               | ✘       | ✔︎         |
| resource dirs | `mkrscdir!` | ✔︎             | ✔︎               | ✘       | ✔︎         |
| data dirs     | `mkdatdir!` | ✔︎             | ✘               | ✔︎       | ✘         |
| target dirs   | `mktgtdir!` | ✔︎             | ✔︎               | ✔︎       | ✘         |
| temp dirs     | `mktmpdir!` | ✘             | ✘               | ✘       | ✘         |