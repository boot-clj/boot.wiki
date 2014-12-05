> **Note:** This document describes features that have not yet been merged
> with the master branch. This is a preview of the <samp>2.0.0-rc1</samp>
> release.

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

## Env Keys

<dl>
  <dt><samp>:resource-paths #{"foo" "bar/baz"}</samp></dt>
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

