When using [Cider](https://github.com/clojure-emacs/cider) you want your REPL to use Cider's middlewares so stack traces in Emacs are nicely formatted, etc. (You'll need to use the latest Cider, rather than 0.8.2 stable.) Here's how to do it:

1. Make sure your version of boot is recent by running `boot -u`.**

2. Make your `$BOOT_HOME/profile.boot` or `build.boot` look like the following. `$BOOT_HOME/profile.boot` is preferred so that you don't force other people to default to Cider, even though they really should.

    ```clojure
    (require 'boot.repl)
    (swap! boot.repl/*default-dependencies*
           concat ''[[cider/cider-nrepl "0.9.1"]])
    
    (swap! boot.repl/*default-middleware*
           conj 'cider.nrepl/cider-middleware)
    ```
   **NOTE:** Make sure to have an `'` (apostrophe) before `[[cider/cider-nrepl "0.9.1"]]`.
   (If it's not shown here that means Github's syntax highlighting is still broken.)

3. Run REPL as usual with `boot repl`.

Adding `clj-refactor` works the same way, just add `[refactor-nrepl "VERSION-HERE"]` and `refactor-nrepl.middleware/wrap-refactor` respectively.

You can find more documentation in commit [1a765793](https://github.com/boot-clj/boot/commit/1a76579304e816d3407a00c114b0bd4a8b82a549)