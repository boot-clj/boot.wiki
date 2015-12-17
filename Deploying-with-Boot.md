Boot comes with a built-in push task that allows you to deploy artifacts to Maven repositories. Noteworthy are the `repo` option, which is an alias to the deployment target, and the `gpg-sign` option, a boolean switch that enables artifact signing.

### Deploy repository credentials

**(Applies to the upcoming 2.5.0 release).**

Deploying can require additional credentials (like Clojars). You can provide these credentials to `push` task via `:repo-map` option: `(push :repo-map {:username "user" :password "pass"})`.

When you don't want to expose them (public `build.boot`, for example), you can leverage a built-in facility. 
 
```clojure
(configure-repositories!
  (fn [{:keys [url] :as repo-map}]
    (->> (condp re-find url
           #"^https://example\.org/repo"
           {:username (get-sys-env "EXAMPLE_USER" :required)
            :password (get-sys-env "EXAMPLE_PASS" :required)}
           #".*" nil)
         (merge repo-map))))
```
If, instead of environment variables, you prefer to have your credentials in a gpg encrypted file, you can leverage the same facility. 

```clojure
(configure-repositories!
  (let [creds-file (File. (boot.App/bootdir) "credentials.gpg")
        creds-data (gpg-decrypt creds-file :as :edn)]
    (fn [{:keys [url] :as repo-map}]
      (merge repo-map (creds-data url)))))
```

A good place to put this is in your `boot.profile`. Please note that now you can just write `(push :repo "clojars")`.

Similar to Leiningen, Boot also supports reading the credentials from GPG encrypted file on Boot home directory (`$BOOT_HOME/credentials.clj.gpg`) and environment variables. Check `push` task help for complete options.

- Leiningen documentation about repository authentication, including documentation for creating the GPG encrypted credentials file: https://github.com/technomancy/leiningen/blob/master/doc/DEPLOY.md#authentication

### GPG setup

**(Applies to the upcoming 2.5.0 release).**

Boot will use system GPG binary (`$BOOT_GPG_BINARY`) to sign the artifacts and to read encrypted credentials file. This means that Boot will use your existing GPG configuration.

If you need to specify specific signing key or to provide passphrase for key from Boot, check `push` task documentation.