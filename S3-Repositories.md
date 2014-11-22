Boot supports resolving dependencies from S3 repositories with [s3-wagon-private](https://github.com/technomancy/s3-wagon-private).

You can resolve dependencies in S3 repositories with a call to `set-env!` that includes `:wagons`, `:repositories`, and `:dependencies`:

```clojure
(set-env! :wagons       ''[[s3-wagon-private "1.1.2"]]
          :repositories ''[["private" {:url "s3p://mybucket/releases/"
                                       :username "some-username"
                                       :passphrase "some-passphrase"}]]
          :dependencies ''[[acme/s3library "1.0.0"]])
```