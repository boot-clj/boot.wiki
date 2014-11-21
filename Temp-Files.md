
Build workflows necessarily involve the filesystem because it's not practical
to send file contents around in memory as function arguments, and because we
want to be able to leverage existing JVM tooling that generally operates on
things in the class path and not on in-memory data structures.

Complex `project.clj` files typically name numerous places on disk where
plugins should either emit or expect files for various purposes. Unfortunately,
because the places on disk are global to the build process and are possibly
shared by independent destructive processes, configuring builds this way is
brittle.

To aid in task composition, and to alleviate the difficulty inherent in
coordinating globally addressable places, boot does things differently.

## Definitions

In developing the model for boot's treatment of the side-effecting nature of
build tasks, it's helpful to map out the types of tasks and files that comprise
a typical build process.

### Types of Tasks

Boot build processes usually consist of two main types of tasks:

* **Build**
  * compile things, emit code, etc.
  * consume and produce intermediate or source files
* **Package**
  * create JAR files, executables, etc.
  * consume intermediate files to produce final artifacts.

> Note that tasks may perform activities of one or both types.

### Roles of Files

From a task's point of view files in the build set fulfill two principal roles.
These roles express the creator's intent with respect to how tasks will use
them:

* **Input**
  * may be compiled or processed
  * on the build class path
  * consumed by build tasks
  * created by build tasks
* **Output**
  * may be incorporated into final artifacts
  * emitted by boot to the target directory
  * consumed by packaging tasks
  * created by build or packaging tasks

> Note that these roles represent orthogonal concerns. A given file may belong
> to either or both roles.

### Fileset Components

Given that files relevant to the build process can be characterized by the two
main roles listed above, we can divide the build fileset into four components,
corresponding to the four permutations of input and/or output roles:

 type         | input? | output? | example
--------------|:------:|:-------:|:---------
 **resource** | ✓     | ✓      | HTML files, Clojure source (without AOT)
 **source**   | ✓     | ✗      | Java source, Clojure source (with AOT)
 **asset**    | ✗     | ✓      | ??
 **cache**    | ✗     | ✗      | Various files needed during build

The relationship between roles and components is one of consumer and producer.
When a task consumes files from the fileset it is interested in obtaining a
set of files with the input or output role(s). On the other hand, when a task
creates files it assigns these roles by adding them to the cache, asset, source,
or resource component.

> The input/output roles of a file indicate the _intent_ of the entity that
> created the file. This entity could be the user or another task. Users and
> tasks express their intent when creating files by adding these files to one
> of the four components listed above.

## Fileset Lifecycle

Foop.

[fileset diagram]: https://drive.google.com/uc?export=download&id=0B3j9XOWClsuYeHE4M0dJUEJldUE
