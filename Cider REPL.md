When using [Cider](https://github.com/clojure-emacs/cider) you want your REPL to use either Cider's middlewares so stack traces in Emacs are nicely formatted etc. Here's how to do it:

> You can add the things below to your `~/.profiles.boot` or per project in `build.boot`. As developers might use different tools `~/.profiles.boot` is usually more sensible.

**0. Make sure your version of boot is recent by running `boot -u`.**

**1. Set REPL dependencies that are loaded lazily as the `repl` task is run:**

    (swap! boot.repl/*default-dependencies*
           concat '[[cider/cider-nrepl "0.7.0"]])

**NOTE:** Make sure to have an `'` (apostrophe) before that top-level vector.
(If it's not shown here that means Github's syntax highlighting is still broken.)

**2. Set REPL middleware that's equally loaded lazily:**

    (swap! boot.repl/*default-middleware*
           conj 'cider.nrepl/cider-middleware)

**3. Run REPL as usual with `boot repl`.**

> You can find more documentation in commit [1a765793](https://github.com/boot-clj/boot/commit/1a76579304e816d3407a00c114b0bd4a8b82a549)