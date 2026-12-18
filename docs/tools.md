# Formatting and editor integration

## Format Prolog

The formatter applies the Koorero style to one or more files, with four-space
indentation and one top-level body goal per line.

```sh
koorero fmt src/main.pl src/routes.pl
```

Use `--check` in CI. It prints the paths that would change and exits with
status `1` if any file needs formatting. Status `0` means all files passed.
Check mode leaves your files untouched.

```sh
koorero fmt --check src/main.pl src/routes.pl
```

The developer engine currently takes `--lsp` and `--mcp`. The
[unified CLI design](cli-surface.md) proposes `koorero serve lsp` and
`koorero serve mcp`.

## Connect an editor

Use `koorero` as your editor's LSP command. Pass `--lsp` and the absolute
project directory as separate arguments. The developer runtime speaks LSP
over standard input and output.

```sh
koorero --lsp "$PWD"
```

## Connect an MCP client

Use `koorero` as the command in your stdio MCP client. Pass `--mcp` and the
absolute project directory as separate arguments.

```sh
koorero --mcp "$PWD"
```

The stdio server supports project and dependency inspection, predicate
search, formatting previews, and refactoring previews and application.
