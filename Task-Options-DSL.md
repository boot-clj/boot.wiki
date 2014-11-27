
Boot tasks are intended to be used from the command line, from a REPL, in the
project's `build.boot` file, or from regular Clojure namespaces. This requires
support for two conceptually different calling conventions: with command line
options and optargs, and as s-expressions with argument values.

## Example

To get an idea of how this correspondence works consider the following simple
example task (you can start a boot REPL and type this in):

```clojure
(deftask options
  "Demonstrate the task options DSL."
  [a an-option VAL    kw   "The option."
   c counter          int  "The counter."
   f flag             bool "Enable flag."
   o other-option VAL str  "The other option."]
  *opts*)
```

```clojure
boot.user=> (options "-h")
Demonstrate the task options DSL.

Options:
  -h, --help              Print this help info.
  -a, --an-option VAL     Set the option to VAL.
  -c, --counter           Increase the counter.
  -f, --flag              Enable flag.
  -o, --other-option VAL  Set the other option to VAL.
nil
```
```clojure
boot.user=> (doc options)
-------------------------
boot.user/options
([& {:keys [help an-option counter flag other-option], :as *opts*}])
  Demonstrate the task options DSL.

  Keyword Args:
    :help          bool  Print this help info.
    :an-option     kw    The option.
    :counter       int   The counter.
    :flag          bool  Enable flag.
    :other-option  str   The other option.
nil
```
```clojure
boot.user=> (options "-a" "foo")
{:an-option :foo}
```
```clojure
boot.user=> (options "--an-option" "foo")
{:an-option :foo}
```
```clojure
boot.user=> (options :an-option :foo)
{:an-option :foo}
```
```clojure
boot.user=> (options "-ccfa" "foo" "-o" "bar")
{:counter 2, :flag true, :an-option :foo, :other-option "bar"}
```
```clojure
boot.user=> (options :counter 2 :flag true :an-option :foo :other-option "bar")
{:counter 2, :flag true, :an-option :foo, :other-option "bar"}
```

## Usage

Boot tasks are defined with the `deftask` macro. This macro defines functions
that can be called with either keyword arguments or command-line arguments as
strings. Boot exploits this property of tasks when pipelines are created on
the command line.

> **Note:** Tasks take _only_ keyword arguments / command line options. They
> do not take positional parameters.

As with `defn`, arguments in `deftask` are declared in an arglist vector. The
arglist for `deftask` is not, however, a simple vector of binding forms; it is
more similar to the specification passed to [tools.cli].

[tools.cli]: https://github.com/clojure/tools.cli#example-usage
