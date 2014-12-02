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

Pods are Clojure runtimes loaded from separate class loaders, built using the
excellent [shimdandy] library. Pods are:

* **First-class** – create anonymous pods, pass them to functions, etc.

* **Isolated** – pods can be created with arbitrary dependencies and classpaths,
  and these do not affect the environment outside the pod.
  
* **Self-contained** – pods are completely independent Clojure runtimes.

Pods are used to segregate dependencies 

[dependency hell]: http://en.wikipedia.org/wiki/Dependency_hell
[shimdandy]: https://github.com/projectodd/shimdandy
