> **Note:** This document describes features that have not yet been merged
> with the master branch. This is a preview of the <samp>2.0.0-rc1</samp>
> release.

Boot's primary purpose is to bootstrap Clojure applications. This involves
bringing up the JVM, starting a Clojure runtime, and fetching and loading JAR
dependencies from Maven repositories.

These dependencies provide a lot of value, but managing them can be difficult.
Transitive dependencies (i.e. dependencies of dependencies) may conflict with
each other (eg. two different project dependencies themselves depend on
different, incompatible versions of the same transitive dependency). This can
lead to [dependency hell].

[dependency hell]: http://en.wikipedia.org/wiki/Dependency_hell
