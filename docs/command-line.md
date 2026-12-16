# Command line

Koorero currently has separate executables for the Prolog engine, the Rust
project launcher, and the formatter. Each may be named `koorero` in its build
directory. These guides use `$VM`, `$LAUNCHER`, and `$FORMATTER` respectively to
refer to paths to those executables. Use absolute paths so the commands also
work from a project directory.

## Start the Prolog prompt

Run the engine with no arguments to open the interactive top level.

```sh
"$VM"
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
"$VM" routes.pl
```

Then query `route(melbourne, Destination).` at the prompt. You can also load
a file from an active session with `consult('routes.pl').` Load several files
by listing them in order on the command line.

## Run a query from the shell

The engine consults source files first, then runs each `-g` goal in order. Use
an explicit output predicate to print results. Combine the goals into one
quoted argument and call `halt` to exit after printing.

```sh
"$VM" -f routes.pl -g 'findall(D, route(melbourne, D), Ds), write(Ds), nl, halt'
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
"$VM" routes.pl
```
