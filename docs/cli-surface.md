# Koorero CLI surface

Draft for audit. The target is one Rust launcher on `PATH` at `~/.koorero/bin/koorero`. Docker runs Prolog and the developer tools. Paka remains a versioned Prolog project and resolves dependencies.

## Command grammar

`koorero VERB [OBJECT] [OPTIONS AND ARGUMENTS]`

Put the action first and what it acts on second. Omit the object when the verb has a clear default. `koorero install` restores the current project's dependencies. `koorero install commands` selects its declared shell commands and restores dependencies as part of installing them. Use the same object in `koorero list commands` and `koorero uninstall commands PROJECT`.

Name the object when a choice matters. `koorero serve mcp` and `koorero serve lsp` select different protocols. `koorero upgrade self` selects the host launcher. A project name, path, version, or program argument follows the verb and object as an operand or option. `koorero` alone opens the Prolog prompt. Help, version, and compatibility flags keep their existing flag syntax.

## Commands

| Invocation | Purpose | Project required |
| --- | --- | --- |
| `koorero`, `koorero FILE...`, `koorero -g GOAL` | Start the Prolog top level, load files, or run startup goals. Preserve the engine’s `-g`, `--goal`, `-t`, `-f`, and `--` syntax. | No |
| `koorero --project-command MODULE:PREDICATE FILE... -- [ARG...]` | Run an explicit zero-argument Prolog entry point from the given sources. The arguments are available through `argv/1`. | No |
| `koorero init [--index FILE]` | Resolve an existing `project.pl` and create its first `project.lock.pl`. Reuse a valid existing lock. | Yes |
| `koorero update [--index FILE]` | Resolve the manifest again and replace `project.lock.pl`. Exact selectors remain exact. | Yes |
| `koorero install` | Restore the exact library and dependencies in the lock into `deps/`. | Yes |
| `koorero run [COMMAND] [-- ARG...]` | Load declared sources and invoke a `command/2` entry point using the locked VM. Omit `COMMAND` when exactly one is declared. | Yes |
| `koorero fmt [--check] FILE...` | Format explicit files in place. In check mode, print paths that would change. | No |
| `koorero serve mcp [PROJECT_DIR]` | Start the project's MCP server over stdio. | Yes |
| `koorero serve lsp [PROJECT_DIR]` | Start the project's language server over stdio. | Yes |
| `koorero install commands` | Restore the current project's dependencies, then build and install its declared shell commands under `~/.koorero/bin`. | Yes |
| `koorero list commands` | List installed projects, commands, and versions from local records. | No |
| `koorero uninstall commands PROJECT` | Remove an installed project's owned launchers and registration. `PROJECT` is the `project/1` name. | No |
| `koorero upgrade self [--version VERSION]` | Update the host launcher. Defaults to the latest stable launcher release. | No |
| `koorero --version` | Print the local launcher version without starting Docker. | No |
| `koorero --help`, `koorero COMMAND --help` | Print launcher or subcommand help without starting Docker. `-h` is an alias. | No |

Keep `--mcp PROJECT_DIR` and `--lsp PROJECT_DIR` as aliases for existing client configurations. For project commands, find the nearest `project.pl` by walking up from the working directory. For MCP and LSP, an explicit directory selects the project even when the client starts elsewhere.

Top-level engine invocations use the default engine image and explicit source paths. Use `run` to select the project's locked environment and load its declared sources. A project with multiple commands gets a list of valid names when `run` needs a choice. A project can declare test and maintenance entry points and invoke them through `run`.

## Three independent updates

| Operation | Changes | Takes effect |
| --- | --- | --- |
| `koorero upgrade self` | The executable in `~/.koorero/bin`. | Next launcher invocation. |
| `docker pull ghcr.io/koorero/engine:dev` | The local developer image, under the proposed `:dev` tag. | Next formatter, MCP, or LSP invocation. Reconnect an open MCP or LSP session. |
| `koorero update` | The project's resolved VM, Paka, standard library, and transitive dependencies in `project.lock.pl`. | Next `install`, `run`, or `install commands`. |

Pull `ghcr.io/koorero/engine:latest` to refresh the default engine used for standalone Prolog invocations. The developer and default tags are pulled on first use when missing. Cached images support warm and offline invocations. An open session keeps the image it started with. A project run uses the production image by digest, so pulling either mutable tag leaves its chosen VM intact.

The launcher release and engine release have independent versions. `upgrade self` selects the launcher artifact for the host OS and architecture, verifies it against authenticated release metadata, and atomically replaces the executable in the user's install directory. `--version` selects an exact launcher version, including one used for rollback. A failed download or verification leaves the existing launcher usable. An install owned by another package manager reports how to upgrade through that manager.

## Project environment

```sh
koorero init
koorero install
koorero run hello -- 'Ada Lovelace'
koorero serve mcp
```

- `project.pl` declares the project, sources, command entry points, and selectors. Use `paka('VERSION')` for an exact resolver version. `vm/1` and `library/1` accept an exact version, `latest`, or `compatible('4.3')`. `compatible/1` uses SemVer caret semantics, including major zero. `latest` considers stable releases.
- Resolution reads the release catalog and chooses the newest matching VM with a tested library for that platform and exact VM digest, then the newest eligible library for that VM. Paka runs on the latest stable bootstrap VM for the platform. Transitive dependencies come from upstream manifests or explicit declarations in the project's own manifest.
- `project.lock.pl` records the manifest fingerprint, target platform, VM digest, Paka and library artifacts and hashes, and transitive dependency pins and file hashes. Commit it. Keep one platform per lock in the first version. The current published target is Linux ARM64.
- `init` creates the lock if absent. `update` refreshes it. `install`, `run`, and `install commands` require a lock that matches the manifest. An absent lock points to `init`, and a stale lock points to `update`.
- `install` uses `deps/library/` for the standard library and `deps/packages/` for other modules. `run` and `install commands` restore the environment from the existing lock when missing or stale. The launcher supplies the library search paths. There is no shell activation step.
- `--index FILE` overrides `KOORERO_INDEX` for resolution. The default is the Koorero release catalog. `KOORERO_HOME` overrides the user cache root. `KOORERO_GITHUB_TOKEN` is supplied only to resolution and fetch operations that need it. Private artifacts may also require GitHub CLI and GHCR credentials.

| Location | Contents |
| --- | --- |
| `~/.koorero/bin/` | The launcher and installed user commands. |
| `~/.koorero/paka/<version>/` | Verified Paka release cache. |
| `~/.koorero/tools/<project>/` | Installed command records, Dockerfile, and active build reference. |
| `<project>/project.lock.pl` | Reproducible project resolution. |
| `<project>/deps/`, `<project>/.koorero/` | Generated environment and local state. Ignore both in version control. |
| Docker image store | Default, developer, and pinned runtime images. |

Serialize updates to the same project. Verify artifacts before publishing a new lock or switching the dependency tree. A failed restore preserves the previous tree and stops `run` with an error. A fully prepared project can run offline. A cache miss reports the missing artifact or image.

## Installed shell commands

`koorero install commands` prepares dependencies and builds an application image from the locked production VM, staged sources, and verified dependencies. It installs the names from `command/2` into `~/.koorero/bin`. The chosen entry point and built image are recorded with the installed generation. The Dockerfile stays available for inspection.

Installed commands receive the original argument vector, standard streams, and exit status. Access to the caller's directory follows `command_access/2`, such as `cwd_readonly`. Refuse names owned by another installation or a pre-existing executable. A successful reinstall switches all commands from that project together. A failed reinstall leaves the previous generation callable. `uninstall commands` removes owned launchers and registration, leaving shared Docker images and caches available.

## MCP, LSP, and process behavior

Configure an MCP client with command `koorero` and arguments `["serve", "mcp", "/absolute/path/to/project"]`. LSP uses `["serve", "lsp", "/absolute/path/to/project"]`. The launcher starts the developer image with the project mounted. It maps file paths and LSP file URIs between the host and the container. Refactor apply must be able to write project files. Credentials and the Docker socket stay on the host.

Workspace inspection, formatting, navigation, and refactoring can start before project setup. Any future operation that evaluates project code must use the project's locked environment and a compatible debug build. MCP and LSP reserve stdout for their protocols and send diagnostics to stderr. Docker runs them with stdin attached and without a TTY. Ordinary `run` and installed commands preserve pipes, signals, and the child's exit status. Allocate a terminal only for an interactive top level.

Help and version exit `0`. Formatter check exits `1` when files would change. Launcher usage errors exit `2`, and operational failures exit `1`. A launched program owns its exit status. The explicit Prolog entry point defaults to `0` on success, `1` on failure, and `2` on invalid invocation or an uncaught exception. `halt(Code)` supplies the program's own exit status.

## Implementation boundary

The Rust launcher currently provides `init`, `update`, and dependency `install`. The developer engine provides the REPL, direct Prolog entry points, and stdio MCP and LSP. The C# project CLI provides formatting and installed-command builds. The engine release workflow publishes the production image. This draft specifies how to expose those pieces through one launcher, plus the developer image, project `run`, installed command management, and `upgrade self`.

## Decisions to audit

- **First project run.** This draft asks for `init` once and restores `deps/` automatically thereafter. Decide whether `run` should create a missing lock for a fresh project.
- **Image refresh.** This draft uses Docker pulls for the two floating tool images and leaves existing project locks reproducible. Decide whether the launcher should also offer an image refresh command.
- **Developer tooling across VM versions.** The latest developer image handles workspace operations. Query evaluation and debugging need a developer build compatible with the locked VM. The catalog needs a way to record that pairing before those operations are exposed through standalone MCP.
- **Host upgrades and file access.** Choose the release signing mechanism and the mount policy for standalone files and project execution. The launcher needs to preserve paths, pipes, and exit status across the Docker boundary.
