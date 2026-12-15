# Koorero documentation

The public documentation for the Koorero Prolog runtime, standard library, and project tooling.

[Read the Koorero documentation](https://koorerodocs.readthedocs.io/en/latest/).

## Build locally

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/mkdocs build --strict
.venv/bin/mkdocs serve
```

Edit the Markdown files under `docs/`. Read the Docs uses `.readthedocs.yaml` to
build the site from `main`.
