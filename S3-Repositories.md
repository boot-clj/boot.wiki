Boot supports resolving dependencies from S3 repositories with [s3-wagon-private](https://github.com/technomancy/s3-wagon-private).

You can resolve dependencies in S3 repositories with a call to `set-env!` that includes `:wagons`, `:repositories`, and `:dependencies`:

```clojure
(set-env! :wagons       ''[[s3-wagon-private "1.1.2"]]
          :repositories ''[["private" {:url "s3p://mybucket/releases/"
                                       :username "AKIA2489AE28488"
                                       :passphrase "98b0b104ca1211e19a6c"}]]
          :dependencies ''[[acme/s3library "1.0.0"]])
```

This loads the `acme/s3library` JAR from the S3 repository at `s3p://mybucket/releases/`.

> **Note:** Username and passphrase above correspond to your AWS access and secret keys, respectively.