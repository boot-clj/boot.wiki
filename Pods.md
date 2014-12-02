> **Note:** This document describes features that have not yet been merged
> with the master branch. This is a preview of the <samp>2.0.0-rc1</samp>
> release.

Boot's primary purpose is to bootstrap Clojure applications. This involves
bringing up the JVM, starting a Clojure runtime, and fetching and loading JAR
dependencies from Maven repositories.

Automatic resolution of dependencies is great, but you can easily end up in
[dependency hell] if you aren't careful. Boot provides a mechanism by which
dependencies can be isolated from each other: we call this technique _pods_.

## Overview

Pods are self-contained Clojure runtimes, built using the excellent [projectodd/shimdandy]
library. Pods can be created and destroyed at any time. Pods are first-class
objects. Pods can be created by code running in another pod.

[dependency hell]: http://en.wikipedia.org/wiki/Dependency_hell
[projectodd/shimdandy]: https://github.com/projectodd/shimdandy
