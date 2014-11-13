
Build workflows necessarily involve the filesystem because it's not practical
to send file contents around in memory as function arguments.  Complex
`project.clj` files typically name numerous places on disk where plugins
should either emit or expect files for various purposes.

Unfortunately, because the places on disk are global to the build process and
are possibly shared by independent destructive processes, configuring builds
this way is brittle.

To aid in task composition, and to alleviate the difficulty inherent in
coordinating globally addressable places, boot does things differently.

### Boot's Tempdir Model

The boot build process can be imagined as a pipeline of tasks. Each task
takes the build environment and working file set as input and performs a
transformation of some kind on the file set. Tasks are executed sequentially
so the process can be thought of as a transducer stack applied to the file
set to produce the set of final artifacts.

From a task's point of view there are really only two kinds of files in the
file set: **input files** and **output files**.

* **Input** – the subset of files that **MAY** be compiled or processed by
  the task. These files are on the build class path, and this category
  normally includes almost all of the files in the file set.

* **Output** – the subset of files that **MUST** be emitted as final artifacts
  of the build. These are files that will end up in JARs or other packaging,
  emitted to the target directory, etc.

Note that these subsets are not normally disjoint. Usually there is a lot of
overlap between them.
