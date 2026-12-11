# book-ingestion-python

Turns EPUB and PDF books into chapter-segmented markdown files, stored in SQLite for search.

It is the ingestion side of [book-mcp-server](https://github.com/tstephx/book-mcp-server), which uses the resulting library for semantic search from an MCP client.

## Run it

```bash
uv sync --extra converters      # Python 3.10+; add --extra embeddings for semantic search
uv run book-ingestion init      # create the database and data/ directories
uv run book-ingestion process path/to/book.epub
uv run book-ingestion list
```

Process a whole folder with `uv run book-ingestion batch path/to/books` (add `--dry-run` to preview). Other commands: `audit`, `diagnose`, `validate`, `resplit`; see `--help`.

Tests: `uv sync --extra converters --extra dev && uv run pytest`.

More detail (project layout, schema, troubleshooting) is in [docs/README-full.md](docs/README-full.md). Licensed under [MIT](LICENSE).
