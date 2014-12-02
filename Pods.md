> **Note:** This document describes features that have not yet been merged
> with the master branch. This is a preview of the <samp>2.0.0-rc1</samp>
> release.

Boot's primary purpose is to bootstrap Clojure applications. This involves
bringing up the JVM, starting a Clojure runtime, and fetching and loading JAR
dependencies from Maven repositories.

Boot provides the means to manage this bootstrapping process from within your
project's Clojure code. This is a powerful thing but it also introduces a new
concept: the separation of bootstrapping code from application code.
