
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

## Fileset Model

The boot build process can be imagined as a pipeline of tasks (or to be fancy
you may imagine a stack of stateful transducers) processing a file set.

> Tasks take the build environment and working file set as input and perform
> some sort of transformation on the file set.

In developing the model for boot's treatment of the side-effecting nature of
build tasks, it's helpful to map out the types of tasks and files that comprise
a typical build process.

### Types of Tasks

Boot build processes usually consist of two main types of tasks: **build
tasks** and **packaging tasks**.

* **Build** – tasks that compile things, emit code, etc. These tasks deal with
  what the user would consider to be intermediate or source files.

* **Package** – tasks that create JAR files, executables, etc. These tasks take
  intermediate files as input and produce what the user would consider to be
  final artifacts.

> Note that tasks may perform activities of one or both types.

### Types of Files

From a task's point of view there are really only two kinds of files in the
file set: **input files** and **output files**.

* **Input** – the subset of files that **MAY** be compiled or processed by
  the task. These files are on the build class path, and this category
  normally includes almost all of the files in the file set. **Build tasks**
  consume these files.

* **Output** – the subset of files that **MUST** be emitted as final artifacts
  of the build. These are files that will end up in JARs or other packaging,
  emitted to the target directory, etc. **Packaging tasks** consume these.

> Note that these categories represent orthogonal concerns and there is usually
> overlap between them.

## Fileset Lifecycle

Foop.

![][fileset diagram]

[fileset diagram]: https://drive.google.com/uc?export=download&id=0B3j9XOWClsuYeHE4M0dJUEJldUE
