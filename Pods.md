**Pods are only relevant to you of you want to extend Boot with your own tasks. 
If you're just getting started with Boot you probably don't need to worry about them.**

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

The primary avenue of attack when faced with dependency hell is **isolation**.
Dependencies are separated into logically independent subsets that provide
specific functionality. Pods are created and these dependencies loaded in them.
Expressions can then be evaluated in these pods to do work or compute.

> _**Note:** pods are separate Clojure runtimes. Clojure objects created in one
> pod can't be used in another (each runtime has its own protocol implementations
> and class definitions which are not accessible from other runtimes)._

## Pods API

The pods API is defined in the [boot.pod] namespace. This namespace contains
functions useful for managing dependencies and classpaths. It is available in
any pod.

<dl>
  <dt><samp>(make-pod env)</samp></dt>
  <dd>
    Creates a new pod with the given [[boot environment|Boot-Environment]]
    <code>env</code> and returns it.
  </dd>

  <dt><samp>(destroy-pod pod)</samp></dt>
  <dd>
    <p>Prepares the <code>pod</code> so it can be collected as garbage by the
    JVM.</p>
    <p><em>Note that this won't shut down threads running in the pod other
    than the Clojure agent pool, and running threads can prevent the pod from
    being reaped by the garbage collector.</em></p>
  </dd>

  <dt><samp>(with-eval-in pod body&#42;)</samp></dt>
  <dd>
    <p>Evaluate the <code>body</code> expressions in the <code>pod</code> and
    return the result. The <code>body</code> expressions are
    <a href="https://github.com/brandonbloom/backtick">templates</a>.</p>

    <p><em>The <samp>body</samp> and result must be able to be printed by
    <samp>pr-str</samp> and then read by <samp>read-string</samp>.
  </dd>

  <dt><samp>(with-call-in pod expr)</samp></dt>
  <dd>
    <p>Evaluate the <code>expr</code> expression in the <code>pod</code> and
    return the result. The <code>expr</code> expression is a
    <a href="https://github.com/brandonbloom/backtick">template</a>. It must
    be a list whose first item is a namespace-qualified symbol (the function
    to call).</p>

    <p><em>The <samp>expr</samp> and result must be able to be printed by
    <samp>pr-str</samp> and then read by <samp>read-string</samp>.
  </dd>

  <dt><samp>(.require pod ^String ns)</samp></dt>
  <dd>
    Does <code>clojure.core/require</code> of the namespace <code>ns</code> in
    the given <code>pod</code>.
  </dd>

  <dt><samp>(.invoke pod ^String f args&#42;)</samp></dt>
  <dd>
    <p>Invokes the function denoted by <code>f</code> (of the form
    <code>"namespace/name"</code>) with the given <code>args</code> and returns
    the result.</p>

    <p><em>The <samp>args</samp> and result must not be Clojure objects.</p>
  </dd>
</dl>

### Pod Pool Service

Pods can take some time to warm up, so it's sometimes useful to maintain a
pool of pods in reserve, ready for use.

<dl>
  <dt><samp>(pod-pool env :size ... :init ... :destroy ...)</samp></dt>
  <dd>
    Creates a pool of pods such that there will always be <code>size</code>
    pods available. Returns a pool service object.
  </dd>

  <dt><samp>(pool-service)</samp></dt>
  <dd>
    Invoking a <code>pool-service</code> object with no arguments obtains a reference to the
    current active pod in the pool.
  </dd>

  <dt><samp>(pool-service :refresh)</samp></dt>
  <dd>
    Invoking a <code>pool-service</code> object with the <code>:refresh</code>
    argument destroys the current active pod and replaces it with another from
    the pool.
  </dd>

  <dt><samp>(pool-service :shutdown)</samp></dt>
  <dd>
    Invoking a <code>pool-service</code> object with the <code>:shutdown</code>
    argument destroys all pods in the pool and shuts down the service.
  </dd>
</dl>

## Creating Pods Based on Current Env

Pods are bootstrapped with the [[environment|Boot-Environment]] passed to the
`make-pod` function. Usually this env will have different dependencies from the
parent pod. However, most of the time you will want to pass the current Maven
repo settings to the pod (eg. repositories, mirrors, etc.), and most of the
work done in pods needs access to things on the classpath of the parent. Thus,
in almost every case you want to do something like this:

```clj
(make-pod
  (update-in (get-env) [:dependencies]
             conj '[foo/bar "1.2.3"]))
```

rather than something like this:

```clj
(make-pod {:dependencies '[[foo/bar "1.2.3"]]})
```


[dependency hell]: http://en.wikipedia.org/wiki/Dependency_hell
[shimdandy]: https://github.com/projectodd/shimdandy
[boot.pod]: https://github.com/boot-clj/boot/blob/master/boot/pod/src/boot/pod.clj
[templates]: https://github.com/brandonbloom/backtick
