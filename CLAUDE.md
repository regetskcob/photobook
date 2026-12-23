# photobook

Public layout engine for print-ready photobook PDFs, also packaged as a Claude skill
(`skill/`). Overview in `README.md`, details in `docs/`.

- The engine (`photobook/`) contains no book data and no product geometry: books are a `book.json`, print products live in `profiles/`, formats in `schema/`.
- Before every push, the same as the CI: `pyflakes photobook scripts tests examples` and `python -m unittest discover tests`.
- Public repository: no private photos, names or book texts. The demo in `examples/` is the only book here.
- Code, docs and issues in English, commits in German.
