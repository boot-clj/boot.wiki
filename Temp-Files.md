
Build workflows necessarily involve the filesystem because it's not practical
to send file contents around in memory as function arguments.  Complex
`project.clj` files typically name numerous places on disk where plugins
should either emit or expect files for various purposes.

Unfortunately, because the places on disk are global to the build process and
are possibly shared by independent destructive processes, configuring builds
this way is brittle.

Additionally, programs running on the JVM are organized around the classpath,
which is essentially an overlay filesystem wherein entries from many different
JAR files expose resources via relative paths. Normally, procedures that access
these classpath resources don't know or care exactly which JAR file they're
coming from.

To aid in task composition, and to alleviate the difficulty inherent in
coordinating globally addressable places, boot does things differently.

> Tasks only manipulate temporary files in anonymous temporary directories
> managed by boot. They do not access the user's source files directly, nor
> do they emit files to the target directory.

### The Rules Of Boot Tempdirs

1. Tasks **MUST NOT** create or read files in named directories. Boot provides
   facilities for creating boot-managed, anonymous temp directories in which
   tasks may create subdirectories and files. Boot also provides functions for
   obtaining the files in these directories.

3. Tasks **MUST NOT** delete files directly. Boot provides facilities for
   safely deleting files from the fileset.

2. Tasks **MUST NOT** modify files created by other tasks. Instead, tasks
   write a copy into a tempdir and delete the original.

### Boot's Tempdir Model

In order to correctly model the side-effecting nature of the build process
we identify two kinds of files that might be present during a build:

1. **Source** – files that are relevant only to the build process, and not
   to the final product of the build. For example, Java source files are not
   normally included in JAR files and can't be used directly, so they would
   be considered to be in this category.

2. **Resource** – files that are relevant to the final product or to both the
   build process and the final product.
