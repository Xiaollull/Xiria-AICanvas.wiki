# Development and CI

## Local commands

```text
npm ci                 # install Node dependencies from the lockfile
npm run dev            # start the app (same entry point as npm start)
npm run build          # production Vite build
npm run inference      # run the Python inference service on its own
npm run test:setup     # Node test suite: node --test scripts/*.test.mjs
npm run test:backend   # Python test suite: unittest discover -s backend/tests -p "test_*.py"
```

The Python tests live in `backend/tests/`, beside the modules they cover rather than among them.
Each test file puts `backend/` on the import path itself, so a single file also runs on its own:
`python -m unittest backend.tests.test_residency` from the repository root.

`npm run setup:cli -- --diagnose` prints the machine detection, the driver ceiling and the wheel
selection without installing anything. It is the fastest way to see what setup *would* choose.

> Do not copy `node_modules` or `.venv` between operating systems. Recreate both with
> `npm run setup` on the target machine.

## What the two suites cover

The Node suite covers the setup planner, the download and update machinery, release packaging, the
model pickers and catalog handling, and the plugin registry. It runs without a GPU and without a
Python environment.

The Python suite covers the inference server and every pipeline, including the weight loaders. It
needs the project `.venv`. Neither suite downloads model weights, so both are safe to run on any
machine — but neither is a substitute for a real generation on a real GPU before a release.

## GitHub Actions

### Cross-platform verification

Runs on **every push and pull request**, on both `windows-latest` and `ubuntu-latest`:

1. `npm ci`
2. `npm run setup:cli -- --diagnose --source=official --torch=cpu`
3. Fast Node checks (failures are quoted into the run summary)
4. Node and Python syntax checks
5. `npm run build`

It deliberately does **not** create a project virtual environment, install CPU PyTorch or backend
requirements, or run backend tests. Run the complete backend suite and real GPU validation locally.

### Environment setup validation

Manual only: **Actions → Environment setup validation → Run workflow**. Choose `both`, `windows` or
`ubuntu`, then choose the allowed package source (`official`, `aliyun` or `tsinghua`). It runs
`setup:cli` with CPU PyTorch and `--without-xformers`, verifies the project `.venv`, performs a
minimal backend import and compile smoke test, and builds Vite.

Use it to validate a genuinely clean environment without spending your own connection on the
downloads. It does consume GitHub Actions minutes and download budget, which is why it is not
automatic.

### Release

Documented separately in [Release process](Release-process).

## Documentation

Two surfaces, deliberately non-overlapping:

- **[The Pages site](https://xiaollull.github.io/Xiria-AICanvas/)** is the versioned manual. It is
  plain hand-written HTML under `docs/` on the default branch with a `.nojekyll` marker, served
  directly with no build step, in English and Simplified Chinese. Edit the HTML, push, done.
- **This wiki** is the unversioned companion: troubleshooting, the support matrix, and these notes.
  It is not shipped with a release and can be corrected without cutting one.

The repository `README.md` and `README.zh-CN.md` stay short on purpose and link to both. `docs/` is
outside the release allowlist, so nothing here is packaged into `XirAI-<version>.7z`.
