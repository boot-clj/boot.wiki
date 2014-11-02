Build workflows typically involve the coordination of file names, because it's not practical to send file contents around in memory as function arguments.  In build tools like Leiningen, the bulk of any given `project.clj` is typically naming various "places" on disk where plugins should either emit or expect files.

Unfortunately, because the files at these places are global to the build process and have possibly independent lifecycles, configuring builds this way is brittle.  The `lein clean` epidemic is one effect of the problems inherent in parameterizing builds this way.

In order for tasks to compose, and to alleviate the coordination difficulty inherent in global names, boot supplies four functions for obtaining directories on the filesystem managed by boot.  Task authors and consumers can use these functions to obtain directories instead of naming their own directly.  This makes it easier for tasks to implement file-related functionality in ways that will compose well with other tasks.  There is no `boot clean`.

Each "factory function" boot supplies for obtaining a managed directory returns a directory with a different set of affordances.  Possible affordances of managed directories are:

* **classpath?** - `mksrcdir!`, `mkrscdir!`, and `mktgtdir!` will return directories that will be added do the JVM's classpath.
* **sync'd?** - The contents of these directories will end up in the final set of artifacts (these will be in the output directory after the build or included in jar files or other packaging)
* **scoped?** - The contents of these directories will be deleted prior to each build cycle. This ensures that tasks only see the intermediate files created by tasks that are before them in the pipeline.

| description   | factory fn  | input?        | output?         | scoped? | restored? |
|---------------|-------------|:-------------:|:---------------:|:-------:|:---------:|
| source dirs   | `mksrcdir!` | ✔︎             | ✘               | ✘       | ✔︎         |
| resource dirs | `mkrscdir!` | ✔︎             | ✔︎               | ✘       | ✔︎         |
| data dirs     | `mkdatdir!` | ✔︎             | ✘               | ✔︎       | ✘         |
| target dirs   | `mktgtdir!` | ✔︎             | ✔︎               | ✔︎       | ✘         |
| temp dirs     | `mktmpdir!` | ✘             | ✘               | ✘       | ✘         |