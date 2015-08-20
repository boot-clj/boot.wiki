Boot comes with a built-in push task that allows you to deploy artefacts to Maven repositories. Noteworthy are the `repo` option, which is an alias to the deployment target, and the `gpg-sign` option, a boolean switch that enables artefact signing.

### GPG setup

(Applies to the upcoming release).

GPG works out of the box.

* Boot will look for your keyrings in the default location, and will honor the `GNUPGHOME` environment variable to find a custom location.

* Boot will automatically sign with your master key. If more than one master key is found, you will need to set the `BOOT_GPG_USER` environment variable. Your name or email can be used here indiscriminately.

* If you are using GPG as per the book, you will not sign with your master key, as you stored it away somewhere in a bunker, but you will instead with [subkeys](https://wiki.debian.org/Subkeys) derived from it. In this case, please set the ID of your signing key in the `BOOT_GPG_SIGNING_KEY_ID` environment variable. This will tell Boot to skip the master key detection, and jump straight to the right key.