
Build workflows necessarily involve the filesystem because it's not practical
to send file contents around in memory as function arguments.  Complex
`project.clj` files typically name numerous places on disk where plugins
should either emit or expect files for various purposes.

Unfortunately, because the places on disk are global to the build process and
are possibly shared by independent destructive processes, configuring builds
this way is brittle.  Non-determinism rules, and frequently the only recourse
is the disruptive `lein clean`.

To aid in task composition, and to alleviate the difficulty inherent in
coordinating globally addressable places, boot does things differently.

> Tasks only manipulate temporary files in anonymous temporary directories
> managed by boot. They do not access the user's source files directly, nor
> do they emit files to the target directory.

### The Rules Of Boot Tempdirs

1. Tasks **must not** create or read files in named directories. Boot provides
   facilities for creating boot-managed, anonymous temp directories in which
   tasks may create subdirectories and files.

3. Tasks **must not** delete files directly. Boot provides facilities for
   safely deleting files from the fileset.

2. Tasks **must not** modify files created by other tasks. Instead, tasks
   write a copy into a tempdir and delete the original.

Boot shuns the practice of manipulating named places in the filesystem and
favors processing collections of anonymous files. This opens the door for a
number of techniques boot uses to frame filesystem IO in a more functional,
Lispy way.

### Boot's Tempdir Model

In order to correctly model the side-effecting nature of the build process
we must begin by categorizing the main activities that tasks undertake during
the build. We've identified four of them:

1. **Build** – Transform source files (or in-memory data) into artifacts.
   For example: compile Java, generate CSS with Garden, etc.

2. **Package** – Collect artifacts in order to organize them in some way.
   For example: create JAR files, organize files under the `WEB-INF/classes`
   directory in preparation for creating a WAR file, etc.

3. **Service** – Perform some work without modifying or altering artifacts.
   For example: start a web server on localhost, watch files for changes, etc.

4. **Emit** – Deliver artifacts to the target directory. (This is done by
   boot itself, not by tasks.)

Tasks may perform activities from more than one of the above categories, but
generally tasks perform duties in one main category.

Now let's divide the kinds of files tasks might encounter during a build into
categories:

1. **Input** – Files that must be processed in some way before they can be
   used in the final product of the build. These include Java source files,
   SCSS files, ClojureScript source files, etc.

2. **Output** – Files that do not _require_ further processing (but _may_ be
   processed further if desired). These include Java bytecode, JavaScript, etc.
   This category also includes files that may pass through the build process
   intact, sometimes called "resources" in Java parlance.

With tasks and files divided along the above lines, a pattern develops between
file types and task activities. We can make a table, like so:

| activity | ingests                   | creates |
|----------|---------------------------|---------|
| build    | input and output          | output  |
| package  | output                    | output  |
| service  | input and/or output, or ∅ | ∅       |
| emit     | output                    | ∅       |

supplies four functions for
obtaining directories on the filesystem managed by boot.  Task authors and
consumers can use these functions to obtain directories instead of naming
their own directly.  This makes it easier for tasks to implement file-related
functionality in ways that will compose hygienically with other tasks.  There
is no `boot clean`.

Each "factory function" boot supplies for obtaining a managed directory
returns a directory with a different set of affordances.  Possible affordances
of managed directories are:

* **classpath?** - `mksrcdir!`, `mkrscdir!`, and `mktgtdir!` will return
  directories that will be added do the JVM's classpath.

* **sync'd?** - The contents of these directories will end up in the final set
  of artifacts (these will be in the output directory after the build or
  included in jar files or other packaging)

* **scoped?** - The contents of these directories will be deleted prior to
  each build cycle. This ensures that tasks only see the intermediate files
  created by tasks that are before them in the pipeline.

| description   | factory fn  | input | output | scoped  | restored |
|---------------|-------------|:-----:|:------:|:-------:|:--------:|
| source dirs   | `mksrcdir!` | ✔︎     | ✘      | ✘       | ✔︎        |
| resource dirs | `mkrscdir!` | ✔︎     | ✔︎      | ✘       | ✔︎        |
| data dirs     | `mkdatdir!` | ✔︎     | ✘      | ✔︎       | ✘        |
| target dirs   | `mktgtdir!` | ✔︎     | ✔︎      | ✔︎       | ✘        |
| temp dirs     | `mktmpdir!` | ✘     | ✘      | ✘       | ✘        |
