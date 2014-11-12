
Build workflows necessarily involve the filesystem because it's not practical
to send file contents around in memory as function arguments.  Complex
`project.clj` files typically name numerous places on disk where plugins
should either emit or expect files for various purposes.

Unfortunately, because the places on disk are global to the build process and
are possibly shared by independent destructive processes, configuring builds
this way is brittle.

To aid in task composition, and to alleviate the difficulty inherent in
coordinating globally addressable places, boot does things differently.

* All interaction between tasks and the filesystem happens in anonymous,
  boot-managed temporary directories.

* Boot provides facilities that extend some of the affordances and guarantees
  of immutable collections to the temporary directories

> Tasks only manipulate temporary files in anonymous temporary directories
> managed by boot. They do not access the user's source files directly, nor
> do they emit files to the target directory.

### Boot's Tempdir Model

In order to correctly model the side-effecting nature of the build process
we identify two kinds of files that might be present during a build (as part
of the project source or created by tasks):

1. **Input** – files that **MUST** be processed or compiled into some other
   format before being emitted as a final artifact. Java source files are in
   this category; they aren't included in JAR files by default, for example.

2. **Output** – files that **MAY** be processed or compiled into some other
   format, but are appropriate to include with the final artifact. Clojure
   source files are in this category, as are JAR files, JavaScript files,
   Java class files, etc.


### The Rules Of Boot Tempdirs

1. Tasks **MUST NOT** create or read files in named directories. Boot provides
   facilities for creating boot-managed, anonymous temp directories in which
   tasks may create subdirectories and files. Boot also provides functions for
   obtaining the files in these directories.

3. Tasks **MUST NOT** delete files directly. Boot provides facilities for
   safely deleting files from the fileset.

2. Tasks **MUST NOT** modify files created by other tasks. Instead, tasks
   write a copy into a tempdir and delete the original.
