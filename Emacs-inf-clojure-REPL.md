Using `inf-clojure` with `boot` should be a simple task, because there are no external dependencies whatsoever. The simplicity of setup and use may appeal to some, but those who seek a REPL with more advanced functionality should take a look at [CIDER](https://github.com/boot-clj/boot/wiki/Cider-REPL) instead.

Typically, setting `inf-clojure-program` to `boot repl` should _just work_.

``` lisp
(setq inf-clojure-program "boot repl")	 
```

Add the above line to your `.emacs.d`, and run `C-c C-z` from your Clojure source files.

Inf-clojure should have been updated to detect the presence of your boot file, and adde 
If it doesn't work for you, then the cleaner option is to use `inf-clojure` to start a client, starting the server separately in your `build.boot` or in the command line.

Add the following to your Emacs configuration:

``` lisp
(defun run-boot-repl (x)
  (interactive "sEnter Port Number:")
  (run-clojure (format  "boot repl -cp %s" x)))
```

And in your `build.boot`, have `(repl :server true)` or in your command line `boot repl -s`.

Once the nrepl server is started, take note of the port number, and connect to it in emacs by running `M-x run-boot-repl`.