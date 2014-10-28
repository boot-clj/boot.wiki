| description   | env key      | factory fn  | list fn     | on classpath? | sync to target? | scoped? |
|---------------|--------------|-------------|-------------|:-------------:|:---------------:|:-------:|
| source dirs   | `:src-paths` | `mksrcdir!` | `src-files` | ✔︎             | ✘               | ✘       |
| resource dirs | `:rsc-paths` | `mkrscdir!` | `rsc-files` | ✔︎             | ✔︎               | ✘       |
| target dirs   | N/A          | `mktgtdir!` | `tgt-files` | ✔︎             | ✔︎               | ✔︎       |