> **Note:** This document describes features that have not yet been merged
> with the master branch. This is a preview of the <samp>2.0.0-rc1</samp>
> release.

Bootstrapping a Clojure application or building a Clojure project for
deployment or distribution is a complex process. If we want to be able to
fully leverage the richness of the platform we must be able to integrate all
of the various components and technologies that comprise a modern application
or library into a package that can be easily consumed. It is important to do
as much of this work as possible at build time, as this frees consumers from
having to know or care how to perform this work correctly.

This demands a highly flexible, composable architecture. Ideally, the build
process consists of self-contained, modular components combined in different
ways to handle the specific requirements of the project at hand.

## Overview

Boot adopts a model based on another architecture that has proven to be
flexible, powerful, and modular in demanding real-world use: [Ring][Ring servlet]
middleware.

![][ring diagram]

The diagram above shows how a web request (the orange arrow) is processed by
layers of middleware (the concentric circles). The request is handled by the
view (the black circle in the center), where it becomes the response. It then
percolates back through the middleware and is sent off to the client.

What's so great about this setup?

* **Middleware can be composed uniformly:** any two middleware can be composed
  using normal function composition to form new middleware that can then be
  further composed, etc.

* **Handlers are decoupled from each other:** the only communication between
  handlers occurrs via immutable request/response maps. A handler neither
  knows nor cares what the next handler in the stack does or how it operates.

### Boot Task Model

In boot tasks provide the middleware functionality.

* **Tasks are middleware factories** – functions that return middleware. They
  may take configuration arguments and create state that is closed over by the
  middleware they return.

* **Middleware return handlers** – middleware expect a handler when called and
  return a handler. Middleware are composed using `comp`.

* **Handlers process a fileset** – immutable [[fileset|Temp-Files]] objects
  serve the role of Ring's request and response maps. Handlers expect a fileset
  when called and return a fileset (the result of applying the next handler,
  usually).

Boot process flow:

![][fileset diagram]

The diagram above illustrates how a pipeline of task middleware processes a
build. This could happen as a single command line invocation, as a series of
incremental builds using the `watch` task, or even from the REPL via the `boot`
macro.

From top to bottom:

1. **Project directories** – The blue folders represent the various directories
   containing build files that comprise the project. These are divided into
   two categories: the target directory is write-only (boot only creates final
   artifacts here, it never reads from any files this directory contains), and
   the resource, source, and asset directories which are read-only (boot never
   molests these files in any way or creates files here).

2. **Directory watch service** – Uses the native filesystem events API to
   monitor the project directories. Project files are copied into temporary
   directories managed by boot whenever they are modified. Note that the
   actual project directories are not on the JVM's classpath–only these
   temporary directories are. This effectively decouples the project files
   from the classpath.
   
   _Note that this is not the same as the <samp>watch</samp> task. This is a
   background thread used internally by boot. No tasks are run when these
   files change._

3. **Initial fileset object** – When a build is started an initial fileset
   object is created by boot and populated with project files from the
   temporary directories (only those files that are part of the project; no
   files created by previous builds are included). This initial fileset is
   passed to the outermost middleware in the build pipeline for processing.

4. **Middleware pre-processing** – Each layer of middleware is passed a
   fileset object for processing. New files are created in anonymous temporary
   directories that are local to the task and managed by boot. These files
   can be added to the fileset to obtain a new immutable fileset object, which
   can then be committed to disk and passed to the next handler in the pipeline.

5. **Final artifacts emitted** – The boot handler copies artifacts from the
   fileset into the target directory, removing any stale artifacts that may be
   present there from a previous build. The fileset is then returned back up
   the stack.

6. **Middleware post-processing** – Finally, as the fileset percolates back up
   through the middleware layers, each handler has an opportunity to perform
   side effects, if applicable.

   _Tasks don't modify the fileset during the post-processing phase._

### The Role of Tasks in Boot

What roles are appropriate for tasks to perform in boot? Just about any
process or operation can be provided as a task. The functionality of Leiningen
tasks, subtasks, plugins, middleware, profiles, injections, etc. can all be
implemented in boot as modular, composable tasks.

The rest of this document will demonstrate how these various patterns translate
to the world of tasks, and some general guidelines are presented as a basic set
of best-practices to follow.

## Task Anatomy

All tasks have the following anatomical structure:

```clojure
(deftask foop                                   ; [1]
  "Task docstring."                             ; [2]
  [...]                                         ; [3]
  (let [...]                                    ; [4]
    (fn middleware [next-handler]               ; [5]
      (fn handler [fileset]                     ; [6]
        ...                                     ; [7]
        (let [fileset' (... fileset)            ; [8]
              fileset' (commit! fileset')       ; [9]
              result   (next-handler fileset')] ; [10]
          ...                                   ; [11]
          result)))))                           ; [12]
```

1. **The <samp>deftask</samp> macro** – defines a task. Similar to Clojure's
   `defn`.
2. **Docstring** – describes the purpose of the task. _This is required._
3. **Task arguments** – these are described in detail below.
4. **Local state** – tasks can be stateful; local bindings are in the closures
   of the middleware they return.
5. **Middleware** – middleware take the next handler function as arguments.
6. **Handler** – handlers take immutable fileset objects as arguments.
7. **Pre-processing** – tasks can process files from the fileset and create
   their own files in temporary directories. Most build tasks do their work
   here.
8. **Fileset operations** – files created during the build can be added to the
   fileset object, obtaining a new, immutable fileset.
9. **Commit fileset** – syncs the underlying filesystem to the state of the
   immutable fileset object.
10. **Call next handler** – this passes control to the next handler, producing
    the result that this handler will return up the stack later.
11. **Post-processing** – tasks can perform side effects here. Access to the
    final state of the build can be inspected via the `result` fileset.
12. **Return the fileset** – the final state of the build is passed back up
    the stack.

[fileset diagram]: https://drive.google.com/uc?export=download&id=0B3j9XOWClsuYNXRxSU1VaVhlaDA
[ring diagram]: http://i.stack.imgur.com/hb8dB.png
[Ring servlet]: https://github.com/ring-clojure/ring
[Clojure transducers]: http://clojure.org/transducers
