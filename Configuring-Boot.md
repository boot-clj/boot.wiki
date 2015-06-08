# Configuring Boot and your project

It is useful to distinguish two sets of orthogonal concerns in Boot: configuring Boot itself vs. configuring your Clojure project (that Boot is going to instrument). 

TL;DR Boot itself is configured with environment variables, while your Clojure project is configured with build.boot.

Configuring Boot means controlling the JVM environment **before** your project is loaded. Configuring your Clojure project means declaring dependencies, specifying which tasks to run, etc. Environment variables and boot.properties are used in the first case, profile.boot and build.boot in the latter. 

## Configuring Boot itself

Configuring the java environment that bootstraps Clojure (and your project) is done via environment variables. 
Boot being a self-documented toolchain, you can query the environment variables that Boot understands by invoking `boot -h` on the command line.

*          `BOOT_AS_ROOT`               Set to 'yes' to allow boot to run as root.
*          `BOOT_CLOJURE_VERSION`       The version of Clojure boot will provide (1.6.0).
*          `BOOT_HOME`                  Directory where boot stores global state (~/.boot).
*          `BOOT_FILE`                  Build script name (build.boot).
*          `BOOT_JVM_OPTIONS`           Specify JVM options (Unix/Linux/OSX only).
*          `BOOT_LOCAL_REPO`            The local Maven repo path (~/.m2/repository).
*          `BOOT_VERSION`               Specify the version of boot core to use.
*          `BOOT_COLOR`                 Turn colorized output on or off

A special case that belongs in our Boot configuration chapter is when you want to pin your project to a specific Boot version. This is covered in depth [here](https://github.com/boot-clj/boot/wiki/Keeping-Boot-Up-to-Date), but in a nutshell:
```shell
$ boot -V > boot.properties
``` 
Editing `boot.properties` by hand isn't recommended because it needs to have both BOOT_CLOJURE_VERSION and BOOT_VERSION and it needs to be a valid properties file, hence the output of boot -V. 

Precedence rules: Environment variables override boot.properties.

## Configuring your project

`profile.boot` and `build.boot` configure you Clojure project, they impact the program that runs once clojure is bootstrapped. 

`profile.boot` and `build.boot` are concatenated. Anything you do in `profile.boot` will be evaluated before the expressions in build.boot, so the expressions in `build.boot` can override, redef, etc anything done in `profile.boot`.