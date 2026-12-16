# Formatting and editor integration

## Format Prolog

The formatter applies the Koorero style to one or more files, with four-space
indentation and one top-level body goal per line.

```sh
"$FORMATTER" fmt src/main.pl src/routes.pl
```

Use `--check` in CI. It prints the paths that would change and exits with
status `1` if any file needs formatting. Status `0` means all files passed.
Check mode leaves your files untouched.

```sh
"$FORMATTER" fmt --check src/main.pl src/routes.pl
```

## Connect an editor

Point your editor's LSP client at the **developer engine** with
`--lsp` and an absolute project directory. The server speaks LSP over
standard input and output.

```sh
"$VM" --lsp "$PWD"
```

## Connect an MCP client

Point a stdio MCP client at the developer engine. Use the engine path as
its command and pass `--mcp` and the absolute project directory as two
separate arguments.

```sh
"$VM" --mcp "$PWD"
```

The stdio server supports project and dependency inspection, predicate
search, formatting previews, and refactoring previews and application.
The developer engine provides both LSP and MCP.
