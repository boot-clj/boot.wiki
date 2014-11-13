
Build workflows necessarily involve the filesystem because it's not practical
to send file contents around in memory as function arguments, and because we
want to be able to incorporate existing JVM tooling that generally operates on
things in the class path and not in-memory data structures.

Complex `project.clj` files typically name numerous places on disk where
plugins should either emit or expect files for various purposes. Unfortunately,
because the places on disk are global to the build process and are possibly
shared by independent destructive processes, configuring builds this way is
brittle.

To aid in task composition, and to alleviate the difficulty inherent in
coordinating globally addressable places, boot does things differently.

### File Set Model

The boot build process can be imagined as a pipeline of tasks (or to be fancy
you may imagine a stack of stateful transducers processing a file set).

> Tasks take the build environment and working file set as input and perform
> some sort of transformation on the file set.

In developing the model for boot's treatment
of the side-effecting nature of build tasks, it's helpful to map out the types
of tasks and files that comprise a typical build process.

#### Types of Files

From a task's point of view there are really only two kinds of files in the
file set: **input files** and **output files**.

* **Input** – the subset of files that **MAY** be compiled or processed by
  the task. These files are on the build class path, and this category
  normally includes almost all of the files in the file set.

* **Output** – the subset of files that **MUST** be emitted as final artifacts
  of the build. These are files that will end up in JARs or other packaging,
  emitted to the target directory, etc.

> Note that these subsets are not normally disjoint; they represent orthogonal
> concerns and usually overlap.

#### Types of Tasks

The categorization of files in the file set is useful because it corresponds
directly to the set of files operated upon by the two main types of tasks we
create: **build tasks** and **packaging tasks**.

* **Build** – tasks that compile things, emit code, etc. operating on **input
  files**.

* **Package** – tasks that create JAR files, etc. operating on **output files**.

> Note that tasks may perform activities of one or both types, with each
> activity operating on the corresponding category of files from the file set.

There is also another kind of task: **service tasks**. These are tasks that
don't manipulate the file set, like the `repl` task for instance. But this
category of task is not relevant to the discussion so we'll ignore them for
now.

#### Types of Directories

The types of files in the file set are determined by the type of directory they
are in. Boot provides a means by which directories of the various types can be
obtained. Since there are two types and the types are not disjoint we have
four types of directories: **source**, **resource**, **asset**, and **cache**.

These directories can be specified by the user in their `build.boot` file by
setting the appropriate key with `set-env!`, or they can be anonymous temporary
directories created by tasks during the build using functions in `boot.core`.

|  type    | build.boot        | anonymous       | input | output |
|----------|-------------------|-----------------|:-----:|:------:|
| resource | `:resource-paths` | `resource-dir!` | ✓     | ✓      |
| source   | `:source-paths`   | `source-dir!`   | ✓     | ✗      |
| asset    | `:asset-paths`    | `asset-dir!`    | ✗     | ✓      |
| cache    |                   | `cache-dir!`    | ✗     | ✗      |

> By creating directories of the desired types, tasks inform the build process
> about how the files created in these directories should be treated, without
> explicit communication or configuration.

### File Set Lifecycle

Foo.
