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
middleware. This pattern consists of functional composition of small,
single-purpose transducer-like processes, forming "handler stacks".

[fileset diagram]: https://drive.google.com/uc?export=download&id=0B3j9XOWClsuYNXRxSU1VaVhlaDA
[Ring servlet]: https://github.com/ring-clojure/ring
[Clojure transducers]: http://clojure.org/transducers
