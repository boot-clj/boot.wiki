| description   | factory fn  | classpath? | sync'd? | scoped? |
|---------------|-------------|:-------------:|:---------------:|:-------:|
| temp dirs     | `mktmpdir!` | ✘             | ✘               | ✘       |
| source dirs   | `mksrcdir!` | ✔︎             | ✘               | ✘       |
| resource dirs | `mkrscdir!` | ✔︎             | ✔︎               | ✘       |
| target dirs   | `mktgtdir!` | ✔︎             | ✔︎               | ✔︎       |