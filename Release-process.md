# Release process

Publishing is intentionally strict, because the updater trusts the release feed. Every gate below
exists so that a malformed release fails closed rather than reaching an installed copy of the
program.

## Cutting a release

1. Set the version in `package.json` **and** both version fields in `package-lock.json`. They must
   match each other exactly.
2. Commit on `main`.
3. Push a tag of the form `vMAJOR.MINOR.PATCH` matching that same version.

The workflow triggers on the tag glob `v*.*.*`, then applies the exact stable-version regular
expression before any install, build or packaging work. A tag that does not parse, or whose version
disagrees with the manifests, stops there.

A `workflow_dispatch` run performs **static validation only**. It parses the workflow, checks the
release scripts, and can never reach the publish job. Use it to check the plumbing without
publishing anything.

Re-running the same immutable tag is serialised by a concurrency group, and a second attempt waits
for the first rather than cancelling it.

## The three jobs

| Job | When | What it does |
| --- | --- | --- |
| Static release validation | `workflow_dispatch` only | Parses the workflow and checks the release scripts. Cannot publish. |
| Verify and package | on the tag | Builds `XirAI-<version>.7z`, validates the allowlisted package, and tests the update path. |
| Publish | after packaging | Creates the release and uploads the archive and its `.sha256`. |

## What gets packaged

Packaging is an **allowlist**, not an ignore list. Only these ship:

- Directories: `src`, `backend`, `scripts`, `public`, `assistant`
- Root files: `index.html`, `vite.config.js`, `package.json`, `package-lock.json`, `README.md`,
  `README.zh-CN.md`, the four launchers, the two `.desktop` files, `.env.example`, `.gitattributes`,
  `.gitignore`
- `models/model-paths.json`, `models/recommended-models.json`, `models/yolo-models.json`,
  `models/background-removal-models.json`, `models/README.md`

Anything else in the working tree is invisible to the package, including `docs/`, handoff documents,
`plugins/`, `.venv`, `node_modules`, `dist`, `outputs`, `logs`, `state-cache` and `.cache`. Test
files (`*.test.*`, `test_*`) are excluded even inside allowlisted directories, and so is any folder
named `tests` — which is where the backend suite lives, so a helper module or `__init__.py` placed
beside the tests cannot ship either. A new source file in a managed directory ships automatically
while its test does not.

Consequences worth remembering when adding a file:

- A new module under `src/`, `backend/`, `scripts/`, `public/` or `assistant/` needs no packaging
  change.
- A new **root** file or a new top-level directory will not ship until it is added to the allowlist.
- Documentation added under `docs/` is a website change, not a program change.

## Update-path testing

When a previous stable release exists, the workflow tests updating from it to the new archive. The
initial `v1.0.0` release used an isolated first-release validation instead, since there was nothing
to update from.

Two rules the update itself enforces, which decide how a version must be delivered:

- **Node dependencies must not change.** Replacing `node_modules` under a running process is not
  safe on Windows, so an archive that changes them is refused. Ship such a version as a full package
  for a fresh install.
- **`backend/requirements.txt` may change.** The files are replaced and the Python environment is
  repaired automatically afterwards.

Check both before tagging: a lockfile change silently turns a routine release into a full-install
release.

## Assets and how the updater reads them

The release must carry exactly two assets:

```text
XirAI-<version>.7z
XirAI-<version>.7z.sha256
```

The updater fetches and strictly validates the sidecar before enabling any archive route, and
cross-checks the API digest when one is present. Accelerated mirrors are enabled only after both
assets are published and fully uploaded. Missing, malformed, ambiguous, draft, prerelease or
incorrectly named releases are not offered as an update at all.

This is also why a **draft** release is harmless to leave lying around — it is invisible to the
updater — and safe to delete.

## Before you tag

The workflows do not run backend tests or touch a GPU. That part is on you:

- `npm run test:backend` locally, in the project `.venv`.
- `npm run test:setup`.
- At least one real generation on a real GPU with whichever engine the release touched.

See [Development and CI](Development-and-CI) for what the automated checks do and do not cover.
