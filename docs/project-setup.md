# Projects and dependencies

These commands use the Rust project launcher (`$LAUNCHER` in the
[command-line guide](command-line.md)), Docker, and the GitHub CLI. The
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
"$LAUNCHER" init
"$LAUNCHER" install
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

For a local release catalog, pass `--index FILE` to `init` or `update`.
For private project dependencies, set `KOORERO_GITHUB_TOKEN` in the launcher's
environment so Paka can authenticate its GitHub requests.

```sh
"$LAUNCHER" update --index /path/to/catalog.json
"$LAUNCHER" install
```

The launcher finds the nearest `project.pl` by walking up from the current
directory. The `install` subcommand here materializes the project's dependencies
from `project.lock.pl`.
