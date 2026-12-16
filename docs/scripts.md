# Write a command-line script

Use the engine's `--project-command` mode to consult explicit source files
and run a module's zero-argument entry point. This mode runs one command and
returns a shell exit status.

## Pass arguments

Save this as `greet.pl`.

```prolog
:- module(greet, [main/0]).
:- use_module(library(os)).
:- use_module(library(format)).

main :-
    argv([Name]),
    format("Hello, ~s!~n", [Name]).
```

Run it from the directory containing the file.

```sh
"$VM" --project-command greet:main greet.pl -- 'Ada Lovelace'
```

The output is `Hello, Ada Lovelace!`. Keep the `--` separator even when
your command takes no arguments. Each shell argument after it becomes one
element in the list returned by `argv/1`. Quote arguments with spaces or
shell metacharacters.

List additional Prolog files before the separator if the command needs them.

## Use standard input and output

A command can read from `user_input` and write to the shell's standard output.
Use shell pipes and redirects as you would for any other program. For example,
save this as `line.pl`.

```prolog
:- module(line, [main/0]).
:- use_module(library(charsio)).
:- use_module(library(format)).

main :-
    get_n_chars(user_input, _, Chars),
    format("~s", [Chars]).
```

```sh
printf 'hello from stdin\n' |
  "$VM" --project-command line:main line.pl --
```

## Handle exit status

| Result | Default status |
| --- | --- |
| The entry point succeeds | `0` |
| The entry point fails | `1` |
| The invocation is invalid or the entry point throws an uncaught exception | `2` |

Call `halt(Code)` from the entry point if your application needs a specific
status. Use `--project-command` for status-driven automation. The interactive
startup path reports a failed `-g` goal as a warning and can continue to
later startup goals or the prompt.
