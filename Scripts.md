It's possible to create self-contained, executable Clojure scripts that can bring in Maven dependencies, using a [shebang](http://en.wikipedia.org/wiki/Shebang_%28Unix%29).  Here is an example that runs a game like [Lunar Lander](http://en.wikipedia.org/wiki/Lunar_Lander_%281979_video_game%29):

Put this into a file called `lunarlander.boot`:

```clj
#!/usr/bin/env boot

(set-env! :dependencies ''[[alandipert/hyperturbo "0.0.1-SNAPSHOT"]])
(require '[alandipert.hyperturbo.lunar-lander :refer [run]])

(defn -main [& args]
  (run))
```

> NOTE: Github wiki's syntax formatting is messed up and eats single quotes sometimes.  The vector passed to set-env! above should be quoted.

Make the file executable:

    chmod +x lunarlander.boot

Run the script:

    ./lunarlander.boot