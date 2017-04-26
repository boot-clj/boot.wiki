The boot environment contains the current JVM classpath configuration state.

<dl>
  <dt><samp>(get-env)</samp></dt>
  <dd>Returns the whole environment map.</dd>

  <dt><samp>(get-env key)</samp></dt>
  <dd>
    Returns the value associated with the given <code>key</code>, or
    <code>nil</code> if the <code>key</code> is not found.
  </dd>

  <dt><samp>(get-env key not-found)</samp></dt>
  <dd>
    Returns the value associated with the given <code>key</code>, or
    <code>not-found</code> if the <code>key</code> is not found.
  </dd>

  <dt><samp>(set-env! key val & kvs)</samp><br></dt>
  <dd>
    Sets the values for the given <code>key</code>s. Note that this may produce
    side effects, changes to the JVM's classpath, etc.
  </dd>
</dl>

> **Note:** Env settings must be printable and writable–the env must be able
> to be passed to [[Pods]] to configure them, so the env map must always be
> able to be round-tripped through `pr-str` and `read-string`.

### Replace Env Value

Calling `set-env!` with regular key value pairs replaces the values with the
newly specified ones:

```clj
(set-env! :source-paths #{"foo" "bar"})
```

It's important to understand that this does not always modify the JVM environment
accordingly. For example, it's possible to use `set-env!` to remove dependencies
from the boot env, but dependency JARs cannot be removed from classloaders in the
JVM once they've been added.

### Update Env Value

Since env values must be able to be printed and read by the Clojure reader only
"simple" values can ever be in the env. The `set-env!` function exploits this
so when the env value is a function it applies the function to the current env
value and sets the new value to the result:

```clj
(set-env! :source-paths #(conj % "baz"))
```

The function must, of course, return a valid env value.

## Env Keys

<dl>
  <dt><samp>:resource-paths</samp></dt>
  <dd>
  A set of path strings. These paths will supply the content that will be on the classpath of the initial Fileset, and the files contained will be marked with roles +INPUT,+OUTPUT and so be emitted as final artifacts.
  </dd>

  <dt><samp>:source-paths</samp></dt>
  <dd>
  A set of path strings. These paths will supply the content that will be on the classpath of the initial Fileset, and the files contained will be marked with roles +INPUT,-OUTPUT, so they may be used to generate output but will **not** themselves be emitted as final artifacts.
  </dd>

  <dt><samp>:asset-paths</samp></dt>
  <dd>
  A set of path strings. These paths will not be on the classpath but the files
  contained will be emitted as final artifacts.
  </dd>

  <dt><samp>:directories</samp></dt>
  <dd>
  <p>
  A set of path strings &mdash; the directories on the class path. These are the
  actual temporary directories that boot copies files from source and resource
  paths into before building the project.
  </p>
  <p><em>
  This key is used internally by boot. You probably don't want to alter this, but
  you may need to read from it, for example when creating pods that need special
  class path setup.
  </em></p>
  </dd>

  <dt><samp>:target-path (deprecated)</samp></dt>
  <dd>A path string. This directory is where final artifacts will be written. Default value is <code>"target"</code>. Note that as of Boot 2.5, setting a target directory using <samp>:target-path</samp> has been <em>deprecated</em> in favor of the builtin <em>target</em> task. For more information, see [[Target Directory]].</dd>

  <dt><samp>:dependencies</samp></dt>
  <dd>
  <p>A vector of Maven coordinates (<a href="https://github.com/cemerick/pomegranate/blob/pomegranate-0.3.0/src/main/clojure/cemerick/pomegranate/aether.clj#L628-L637">see pomegranate</a>).
  </p>
  <p>
  <i>Note:</i> Boot will not automatically deal with non-jar files; you must explicitly indicate the type.  For example, for a zipfile dependency, add <code>:extension "zip"</code> to the coordinate vector.
  </p>
  </dd>
  <dt><samp>:exclusions</samp></dt>
  <dd>
  <p>
  A vector of Maven ids to ignore globally when resolving transitive dependencies. Equivalent to adding an <code>:exclusions</code> key to every dependency.
  </p>
  <p>
  <i>Note:</i> Setting <code>:exclusions</code> will exclude the dependencies plus any of their own transitive dependencies, unless another dependency pulls it in. For example if I have <code>[[foo/bar "1.2.3" :exclusions [foop/barp]] [baz/baf "2.3.4"]]</code> in my dependencies, and <code>baz/baf</code> has a transitive dependency on <code>foop/barp</code> you will get the version of <code>foop/barp</code> from there.
  </p>
  </dd>

  <dt><samp>:repositories</samp></dt>
  <dd>
  A vector of Maven repositories (<a href="https://github.com/cemerick/pomegranate/blob/pomegranate-0.3.0/src/main/clojure/cemerick/pomegranate/aether.clj#L639-L650">see pomegranate</a>).
  </dd>

  <dt><samp>:wagons</samp></dt>
  <dd>
  A vector of Maven wagon dependencies (see <code>:dependencies</code>). These
  dependencies should contain <code>wagons.clj</code> files.
  </dd>

  <dt><samp>:local-repo</samp></dt>
  <dd>
  <p>
  The path to the location of the local Maven repository (<a href="https://github.com/cemerick/pomegranate/blob/pomegranate-0.3.0/src/main/clojure/cemerick/pomegranate/aether.clj#L652">see pomegranate</a>).
  </p>
  <p><em>
  This key is used internally by boot. To set the local repository location
  you probably want to use the <code>BOOT_LOCAL_REPO</code> environment
  variable instead.
  </em></p>
  </dd>

  <dt><samp>:offline?</samp></dt>
  <dd>
  <p>
  When set to <code>true</code> dependencies will not be resolved or fetched
  from remote repositories (<a href="https://github.com/cemerick/pomegranate/blob/pomegranate-0.3.0/src/main/clojure/cemerick/pomegranate/aether.clj#L653">see pomegranate</a>).
  </p>
  <p><em>This has no effect on boot's initial bootstrapping phase.</em></p>
  </dd>

  <dt><samp>:mirrors</samp></dt>
  <dd>
  A map of Maven mirrors (<a href="https://github.com/cemerick/pomegranate/blob/pomegranate-0.3.0/src/main/clojure/cemerick/pomegranate/aether.clj#L675-L685">see pomegranate</a>).
  </dd>

  <dt><samp>:proxy</samp></dt>
  <dd>
  A map of Maven proxy configuration (<a href="https://github.com/cemerick/pomegranate/blob/pomegranate-0.3.0/src/main/clojure/cemerick/pomegranate/aether.clj#L665-L673">see pomegranate</a>).
  </dd>

  <dt><samp>:transfer-listener</samp></dt>
  <dd>
  A Maven transfer listener configuration (<a href="https://github.com/cemerick/pomegranate/blob/pomegranate-0.3.0/src/main/clojure/cemerick/pomegranate/aether.clj#L654-L663">see pomegranate</a>).
  </dd>

  <dt><samp>:watcher-debounce</samp></dt>
  <dd>
  Set the debouncing interval (milliseconds) for syncing files from project directories into the boot-managed temporary directories in the fileset. The default is 10. Increasing this may help when there are many files and other processes are editing them in parallel.
  </dd>

  <dt><samp>:checkouts</samp></dt>
  <dd>
  Add dependencies to be considered "checkout dependencies". Format is the same as for <code>:dependencies</code> (eg.  <code>[foo/bar 1.2.3]</code> in <code>build.boot</code>). When a dependency is added using the checkout option it's jar in your local Maven repository will be checked for changes and if the jar is updated it will replace the old jar on the Classpath. Most of the time <code>:checkouts</code> are used in conjunction with running <code>boot watch build-jar</code> (or equivalent) in the checked out project to install new jars as the code is changed.
  </dd>
</dl>