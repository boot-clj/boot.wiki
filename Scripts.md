It's possible to create self-contained, executable Clojure scripts that can bring in Maven dependencies, using a [shebang](http://en.wikipedia.org/wiki/Shebang_%28Unix%29).  Here is an example that runs a game like [Lunar Lander](http://en.wikipedia.org/wiki/Lunar_Lander_%281979_video_game%29):

Put this into a file called `lunarlander`:

```clojure
#!/usr/bin/env boot

(set-env! :dependencies ''[[alandipert/hyperturbo "1.0.0"]])
(require '[alandipert.hyperturbo.lunar-lander :refer [run]])

(defn -main [& args]
  (run))
```

> NOTE: Github wiki's syntax formatting is messed up and eats single quotes sometimes.  The vector passed to set-env! above should be quoted.

Make the file executable:

    chmod +x lunarlander

Run the script:

    ./lunarlander

## Command-line args

If you define a `-main` function, it will be called and passed any command-line arguments.

```clojure
(defn -main [& args]
  ...)
```

You can use Boot's [built-in arg specification macro](https://github.com/boot-clj/boot/wiki/Task-Options-DSL) to get parsing of named args and automatic --help generation as well:

```clojure
(require '[boot.cli :refer [defclifn]])

(defclifn -main
  [a awesome bool "Whether you want this app to be awesome or not. (Default true)"]
  ...)
```

In addition to the raw task `*opts*`, `defclifn` exports trailing-arguments bound to `*args*`:

```clojure
(require '[boot.cli :refer [defclifn]])

(defclifn -main
  [a awesome bool "Whether you want this app to be awesome or not. (Default true)"]
  (println "Named parameters " *opts*)
  (println "List of arguments " *args*))
```


## Calling boot tasks from the script

```clojure
 (boot (some-task))
```