# Command line

## Set up your shell

All examples assume `koorero` is on your PATH. Koorero lives under `~/.koorero`,
with the executable in `~/.koorero/bin`. An installer is still in development.

Add this line to your shell's startup file, such as `~/.zshrc` for zsh or
`~/.bashrc` for interactive Bash. Run it in your current shell to use it
immediately.

```sh
export PATH="$HOME/.koorero/bin:$PATH"
```

Once the command is in place, run `command -v koorero` to check that your
shell resolves it to `~/.koorero/bin/koorero`.

## Command syntax

The [unified CLI design](cli-surface.md) uses `koorero VERB [OBJECT]`.
For example, `koorero install` restores project dependencies.
The proposed `koorero install commands` also builds and publishes the
project's commands to your PATH. `koorero upgrade self` will update the
launcher binary. Docker image pulls and project lockfile updates have
their own workflows.

## Start the Prolog prompt

Run `koorero` with no arguments to open the interactive top level.

```sh
koorero
```

Enter a goal followed by a period. The prompt displays variable bindings.
After an answer with more alternatives, press `;` to ask for the next one or
Enter to stop the search. Enter `halt.` to exit.

```prolog
?- use_module(library(lists), [member/2]).
   true.
?- member(X, [red, green, blue]).
   X = red
;  X = green
;  X = blue.
```

## Load a source file

Save this as `routes.pl`.

```prolog
route(melbourne, geelong).
route(melbourne, ballarat).
```

Pass the file before starting the top level.

```sh
koorero routes.pl
```

Then query `route(melbourne, Destination).` at the prompt. You can also load
a file from an active session with `consult('routes.pl').` Load several files
by listing them in order on the command line.

## Run a query from the shell

The engine consults source files first, then runs each `-g` goal in order. Use
an explicit output predicate to print results. Combine the goals into one
quoted argument and call `halt` to exit after printing.

```sh
koorero -f routes.pl -g 'findall(D, route(melbourne, D), Ds), write(Ds), nl, halt'
```

This prints `[geelong,ballarat]`. Single shell quotes protect the Prolog
expression from shell expansion. For a command whose success or failure
should control a shell script or CI job, use a [script entry point](scripts.md).

| Engine option | Effect |
| --- | --- |
| `-g GOAL`, `--goal GOAL` | Runs a startup goal. Can be repeated. |
| `-t GOAL` | Runs a custom top-level goal in place of the interactive prompt. |
| `-f` | Skips the top-level startup file. |
| `--` | Separates Prolog startup arguments from program arguments. |
| `--help` | Prints the top-level options. |

## Choose a library

The engine loads standard modules with `use_module(library(Name))`. Set
`KOORERO_LIB` to a standard library root when running a standalone engine
against a particular library tree. Set `KOORERO_LIBRARY_PATH` to a
colon-separated list of additional library roots on macOS and Linux.
A library name maps to a `.pl` file under a search root.

If you have [resolved a project](project-setup.md), an invocation from its root
can use both of its local dependency directories.

```sh
KOORERO_LIB="$PWD/deps/library" \
KOORERO_LIBRARY_PATH="$PWD/deps/packages" \
koorero routes.pl
```
