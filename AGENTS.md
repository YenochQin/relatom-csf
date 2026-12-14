# RelAtom CSF

In the RelAtom workspace, also follow the [parent instructions](../AGENTS.md) for
environment setup, build locations, calculation authorization and two-layer Git operations.
Use fish for all user-facing commands and label shell blocks `fish`.

## Scope and ownership

Keep Rust algorithms independent of argument parsing in `src/cli/` (`rcsfs`).
Keep the PyO3 entry in `src/lib.rs` thin. Follow registration in
`src/python_bindings.rs` to the feature-specific bindings.

For Python API changes check the public wrappers and exports in
`relatom_csf/__init__.py`, shared types in `_types.py` and native signatures in
`_relatom_csf.pyi`. Update affected layers together. Preserve `pathlib.Path`
support, validate external inputs and expose Rust types explicitly.

## Environment and checks

Use this checkout's own Python 3.15 `.venv`. In the workspace, set
[`TMPDIR` and `CARGO_TARGET_DIR`](../AGENTS.md#build-directories) before
building. Sync here for setup or dependency changes. Activate before Cargo
so PyO3 uses the intended interpreter.

```fish
uv sync --python 3.15 --no-editable --group lint
source .venv/bin/activate.fish
```

- For Rust changes use `cargo test --release --locked` or a test filter.
  No wheel is needed.
- For Python tests follow [extension staging](docs/development.md#in-tree-extension-used-by-this-repositorys-python-tests).
  Pytest imports the checkout. After Rust changes refresh the staged extension
  from the active Cargo target directory and verify its import path. For native
  workspace builds import `os` in the staging snippet and replace
  `Path("target/release")` with `Path(os.environ["CARGO_TARGET_DIR"]) / "release"`.
  Sync updates the installed wheel only. Avoid `maturin develop`.
- For distributions follow [wheel packaging](docs/development.md#distributable-wheels).
  In the workspace use `uv build --python .venv/bin/python --out-dir "$TMPDIR/dist"`.
  The PEP 517 backend combines separate native CLI and PyO3 wheels. Keep wheel
  and editable hooks, script permissions, RECORD, sdist contents and release
  checks consistent.
- For Workflows integration [reinstall this checkout](../README.md#development-workflow)
  from Workflows and test with its interpreter.

Run affected checks and both suites for binding or format changes. Expand to
full suites for shared contracts. Use the `test` dependencies shared with CI.
After staging, check the Python API and types.

```fish
python -m pytest tests/rcsfs_test.py
ruff check relatom_csf/ tests/
basedpyright relatom_csf/
```

Keep maintained tests self-contained with small realistic fixtures in
`tests/fixtures/` and regressions for changed public behavior. Use `scripts/`
for benchmarks. Keep one-off probes outside test discovery in ignored `temp/`.
Route workspace builds and calculation runs to the parent's `temp/tests/`.
Check documentation links and examples after edits.

## Format constraints

For V3 changes read the [format guide](docs/CSF_DESCRIPTOR_GUIDE.md),
`src/descriptor_schema.rs` for layout and `src/descriptor_v3.rs` for encoding,
decoding and restoration. Reuse the state table in `src/seniority.rs`.

Text and generation limits use physical **2J**. Text CSFs use three lines per
record after a five-line header. Preserve complete Int8 rows with occupation,
physical seniority, **2J+1**, cumulative **2K+1** and separate parity. Preserve
row order, ordered peel coupling, explicit block identity and header binding.

## Git and releases

Use the contributor's configured author and committer. Allow only human
co-authors and omit AI attribution and generated footers. Enable the commit
check per clone with `git config --local core.hooksPath .githooks`.

Use release artifacts for [release validation](docs/releasing.md). Keep version
metadata consistent with `Cargo.toml` and update `docs/CHANGELOG.md` for
release-facing changes. Exclude build outputs, local data, credentials and
machine paths from commits.
