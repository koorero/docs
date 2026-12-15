# Project setup

These commands use the Rust Koorero launcher, Docker, and the GitHub CLI. The
release catalog currently provides a Linux ARM64 VM. Private release artifacts
require GitHub and GHCR access.

## Declare the project

Create a `project.pl` in your project directory.

```prolog
project(my_app).
version('0.0.1').
paka('0.0.1').
vm(latest).
library(latest).
```

`paka/1` selects an exact Paka release. The unary `vm/1` and `library/1`
accept `latest`, an exact version, or a semantic version range such as
`compatible('4.3')`.

## Resolve and install

```sh
koorero init
koorero install
```

`init` caches the selected Paka release and creates `project.lock.pl` if it
is missing. The launcher runs Paka on the latest stable bootstrap VM. The
lockfile records the project's own VM and the exact library and dependency
artifacts.

`install` verifies the locked artifacts and places the standard library in
`deps/library/` and the additional packages in `deps/packages/`.

Run `koorero update` after changing `project.pl` or to refresh the locked
versions. Run `koorero install` again to apply the new lockfile. Commit
`project.lock.pl` and ignore the generated `deps/` and `.koorero/` directories.
