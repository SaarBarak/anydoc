# anydoc fork — SaarBarak/anydoc

## What this fork is for

Two things now, and they have different costs to maintain.

1. **Wiring.** Redirects anydoc's PDF backend to a patched `pdf-inspector`
   build (see `SaarBarak/pdf-inspector`'s own `FORK.md`) that fixes
   Hebrew/RTL text extraction. Cargo's `[patch.crates-io]` and the `ocr`
   extra's pin in `python/pyproject.toml` both name that fork's tag, and
   both must move together — see "The pin is in two places" below.
2. **Feature work.** Azure Document Intelligence OCR dispatch: when a PDF's
   scanned pages would otherwise raise `NeedsOcrError`, they are recovered
   page by page and merged back, and the rest of the document never leaves
   the machine. This is anydoc's own Python source, changed here and not
   upstream.

**This fork used to say its own source was unmodified from upstream, and
that rebasing was therefore close to conflict-free. That stopped being true
when the OCR dispatch landed.** The claim is recorded here as it was, rather
than quietly dropped, because the promise it made — cheap upstream
rebases — is the thing that changed, and whoever does the next one should
know before starting. Rebasing now means merging real changes to
`anydoc/__init__.py`, `anydoc/ocr_clients/`, and `python/pyproject.toml`,
not just re-applying a `Cargo.toml` block.

That was a deliberate trade, not drift: upstream has no OCR escalation and
no plans stated for one, and the pipeline consuming this fork needs Hebrew
scanned pages read rather than rejected. Revisit it if upstream ever grows
its own OCR path — at that point this feature work should move there and
the fork can shrink back to wiring.

## Frozen base

`upstream-base` → `firecrawl/anydoc` @ `0a6a4fd`, tag `v0.2.5` (2026-11-18,
"chore: release v0.2.5 (#231)"). Moved from `261fc25` (2026-08-27) in
SysAgentsHarness#604. The rebase onto it merged upstream's Parse mode
option for `ocr="hosted"` (#199) with this fork's OCR dispatch in
`anydoc/__init__.py`: both `to_markdown` and `to_markdown_bytes` take
`parse_mode` and `on_progress`.

pdf-inspector is pinned to `v1.27.1-fork.1` (upstream 1.27.1 plus that
fork's patches; see its `FORK.md`). anydoc's Rust core compiles against it
unchanged.

## What's on top of the base, in order

1. `d1bae3e` — build: route pdf-inspector through our fork for the RTL
   logical-order fix. **The one commit that actually matters behaviorally**:
   adds the `[patch.crates-io]` redirect in `Cargo.toml` pointing the
   `pdf-inspector` dependency at our patched fork instead of crates.io.
2. `8bd6950`, `847cc18`, `0c73154`, `1c7dd56` — docs describing this fork's
   own install/build story (no-Rust wheel install path, the wheel matrix,
   naming the built asset).
3. `c98757d` — ci: cross-build wheels for every tag on this fork, so a
   consumer doesn't need a Rust toolchain to install it.
4. `23bc3d2` — refactor: rename "in-house" to "rtl-fix" everywhere (this
   fork's own internal naming; unrelated to upstream anydoc).
5. `1e8d65c` — build: pin `pdf-inspector` to `v0.1.8-rtl-fix.2` (superseded
   by the merge commit below).
6. `6191de9` — test: refresh a stale Persian-script test snapshot.
7. `480d783` — Merge upstream/main (v0.2.4) and repoint the fork at
   `pdf-inspector` 1.17.0 — most recent sync + pin bump.

8. Azure Document Intelligence OCR dispatch (`feat/azure-ocr-dispatch`) —
   the first commits here to change anydoc's own behavior. Adds
   `anydoc/ocr_clients/`, the `ocr="reject"` escalation in
   `anydoc/__init__.py`, and the `ocr`/`azure` extras. See "What this fork is for".
9. Per-page extraction-health routing (`feat/page-health`,
   `feat/page-health-routing`, PRs #2 and #6) — flags pages the native
   extractor silently wiped or blanked and routes those specific pages to
   OCR instead of the whole document.
10. Bump both `pdf-inspector` pins from `v1.17.0-rtl-fix.2` to
    `v1.17.0-fork.1` — the first tag under that fork's new naming (see
    "If `pdf-inspector` cuts a new patch tag" below for why). No RTL-fix
    content changed; the new tag is `v1.17.0-rtl-fix.2` plus a build-only
    patch that lets the Python bindings compile without the native OCR
    path (99 crates instead of 262, no ONNX/PDFium/TLS) — exactly the
    install cost this repo's `ocr` extra pays on every install. Verified:
    `cargo test` (Rust), the Python suite installed both bare and with
    `[ocr,azure]`, and a from-source build of the git-tag dependency
    (`pdf-inspector` compiles clean in ~1 minute cold).
11. OCR progress callback (`feat/ocr-progress-eta`) — optional keyword-only
    `on_progress` on `to_markdown` and `to_markdown_bytes`, called with a
    frozen `OcrProgress` (new `anydoc/progress.py`, with the ETA tracker)
    before the first page and after each one. `_parse_ocr` now uses
    `submit` + `as_completed` consumed on the calling thread instead of
    `pool.map`, so callbacks never run on a pool worker; output and merge
    order are unchanged, engines are untouched, and `ocr="hosted"` reports
    nothing. Additive, but it is more of our own `anydoc/__init__.py` to
    merge on the next upstream rebase.

## The pin is in two places

`pdf-inspector` is consumed twice, and both consumers resolve independently:

| Consumer | Declared in | Resolves from |
|---|---|---|
| Rust core, links the crate | `Cargo.toml` `[patch.crates-io]` | the fork tag |
| the OCR dispatch, imports the package | `python/pyproject.toml`, `ocr` extra | the fork tag |

They were not always both redirected. The Python side carried a plain
`pdf-inspector>=1.17.0`, which resolves from PyPI — upstream, without the
RTL fix — so one install held two versions of one library and Hebrew came
back character-reversed from whichever path went through Python, in the
fork that exists to prevent exactly that.

**Move both together, always.** A bump that touches one is the bug.

**`ForkPinTest` in `python/tests/test_anydoc.py` enforces that**, so this is a
rule the build checks rather than one a reader has to remember. Two tests:

- the tag in `[patch.crates-io]` and the tag in the `ocr` extra must match.
  Static, needs nothing installed, and fails at review time on a half-finished
  bump.
- the *installed* `pdf-inspector` must come from the fork URL and from that
  same tag, read out of its `direct_url.json`. A package resolved from PyPI has
  no such file, which is exactly the original failure; a stale venv on an older
  fork tag is the other one this catches.

Removing the second consumer entirely was prototyped and rejected — see
"Rejected: reading through our own bindings" below.

## Rejected: reading through our own bindings

`proto/anydoc-pdf-bindings` (closed PR #3) removes the second consumer instead
of keeping it in step: two PyO3 functions expose the reads the Python layer
needs, against the crate `[patch.crates-io]` already redirects. One resolution,
nothing to keep aligned, and no `git+` direct reference in `pyproject.toml`
(PyPI rejects those in dependencies).

It works — it compiles, and its output is byte-identical to the Python package
on a Hebrew fixture. **It is rejected on maintenance cost, not correctness.**
`python/src/lib.rs` is upstream's PyO3 bridge, a file upstream touches whenever
it adds or changes any API, which makes it the most expensive place in the tree
to carry a fork patch — and in a language the rest of this fork's work
deliberately avoids. It also adds `pdf-inspector` to `python/Cargo.toml`,
another upstream-owned file, changing the build for anyone installing the fork.

The constraint it breaks is recorded: *"Python layer only, no Rust changes, no
changes to `pdf-inspector`"* — `SysAgentsHarness`'s OCR architecture decisions
doc, the page-health routing PRD, and this repo's PR #1 as D1.

The branch is kept, not deleted. It is the right answer if that constraint is
ever lifted, or if tracking upstream stops mattering.

## Branch

**`develop`** is the one long-lived branch — it accumulates every
patch/pin-bump this fork carries, and releases are tagged directly off it
(there is no separate release branch; `main` never receives these commits
— see below). Renamed from `rtl-fix` (item 4 above renamed it from
"in-house" to "rtl-fix"; that name described the *first* patch, not what
the branch actually is now that it carries unrelated changes too — hence
`develop`).

**Working on it, including in parallel:** never commit directly to
`develop`. Cut a short-lived branch off it per patch/feature, run the gates
yourself (see "Before you open a PR" — CI will not run them for you), merge
back via PR when it's done, then re-tag. That's what makes concurrent work by
more than one person safe on a single branch — `develop`'s tip is always
either fully done or not yet touched, never half-finished.

**`main` stays a plain, untouched mirror of upstream** — not a merge
target for `develop`. It has no fork commits and isn't meant to gain any;
it's just an honest "here's vanilla upstream" landing page.

**When to introduce a second branch (a `main-fork` line):** only if either
(a) someone needs to cut a release while another patch is genuinely
mid-flight and can't be merged or set aside, as a recurring situation, or
(b) two deployments need to diverge onto different, separately-maintained
patch sets. Neither applies today — don't create one preemptively.

## Before you open a PR: run the gates locally

**CI is not a gate on this fork, and never has been.** `ci.yml` asks for
`blacksmith-8vcpu-ubuntu-2404`, a third-party runner label that no runner
attached to this repository answers, so every CI run sits queued until
something cancels it. The "canceling since a higher priority waiting request
exists" message a push produces is the concurrency rule tidying up runs that
were never going to start — a symptom, not the cause. Across a recent 40-run
window here: 14 cancelled, 4 still queued, 2 succeeded, and both successes are
`RTL-fix wheels`, the one workflow that asks for `ubuntu-latest`. `release.yml`
has the same label and the same fate.

This is accepted rather than fixed. The fork exists to carry patches, not to
host a build farm, and repointing those labels means editing a file upstream
owns for no benefit to the thing we actually ship. **So the gate is you, before
you open the PR.** Run what the corresponding CI job would have run, and say in
the PR what you ran.

| What you changed | Run |
|---|---|
| Anything at all | `cargo fmt --all --check` |
| Any Rust | `cargo clippy --workspace --all-targets --all-features -- -D warnings` and `cargo test --locked` |
| Anything under `tests/fixtures/` | `cargo test --locked` — see the snapshot note below |
| Any Python | the Python block below, **both ways** |
| `node/`, `wasm/` | the `node` and `wasm` jobs in `ci.yml`; nothing in this fork has needed them yet |

The Python job, reproduced exactly:

```bash
maturin build --release --locked --manifest-path python/Cargo.toml --out dist
uv venv /tmp/ci-venv                       # or python -m venv
uv pip install --python /tmp/ci-venv/bin/python --no-index --find-links dist firecrawl-anydoc
cd <repo root>                             # NOT python/ -- see below
/tmp/ci-venv/bin/python -m unittest discover -s python/tests
```

**Run the Python suite both ways, because the two disagree about what runs.**
CI installs with no extras, so 23 of the 35 tests skip — every Azure test,
every page-health test, and the installed-package half of `ForkPinTest`. A
clean-venv pass proves the package imports and the static checks hold; it
proves almost nothing about the OCR code. Run it again in a venv with
`[azure]` installed to actually exercise that.

Five things that have each cost real time:

- **Run the Python tests from the repo root, never from `python/`.** With
  `python/` as the working directory the source `anydoc/` package dir shadows
  the installed compiled module, and you test the wrong thing. `ci.yml` carries
  the same warning.
- **Adding any file under `tests/fixtures/` requires a snapshot.**
  `tests/snapshots.rs` walks the whole corpus and snapshots each conversion, so
  a new fixture fails `cargo test` until its snapshot is recorded. `cargo insta
  accept` does it; without `cargo-insta` installed, take the `.snap.new` insta
  wrote, delete its `assertion_line:` field, and rename it to `.snap`. **Read
  what it recorded** — a snapshot accepted without reading is a test that
  asserts whatever the bug does.
- **The venv can be stale.** A Hebrew check once "failed" against an install
  still holding PyPI `1.20.0`, long after both pins were correct.
  `ForkPinTest` now catches exactly this, but only if you run it in the venv
  you are actually using.
- **`--locked` means `Cargo.lock` must already be current.** If a dependency
  moved, commit the lockfile in the same PR.
- **Clear `__pycache__` when you flip a constant to check a test has teeth.**
  Python decides a `.pyc` is fresh from the source's mtime and byte length, at
  one-second resolution. Editing a one-character constant there and back —
  `_MAX_WORKERS` from `8` to `1` and back to `8` — changes neither, so the
  "restored" run silently executes the old value and two tests keep failing
  against a file that already reads correctly. Same family as the stale venv
  above: the artifact under test is not the source you are looking at.

  ```bash
  find . -name __pycache__ -type d -not -path "./.venv/*" -exec rm -rf {} +
  ```

Hebrew is still not covered by anything here. The real regression gate is
`tests/test_document_parser.py` in `SysAgentsHarness`, with
`dev/test_documents/bidi_bench/` as a second, synthetic RTL/math/Unicode case.
Run it before a pin bump.

## If `pdf-inspector` cuts a new patch tag

Bump **both** pins on `develop` to the new tag — `[patch.crates-io]` in
`Cargo.toml` *and* the `ocr` extra in `python/pyproject.toml`. Bumping
only the first is the bug described in "The pin is in two places": the Rust
core moves to the new fork build while the Python side keeps resolving
upstream from PyPI, and Hebrew comes back reversed from the Azure path.

`ForkPinTest` fails if you bump one and not the other, and again if your venv
is still on the old tag after both are bumped. Reinstall the extra before
believing a Hebrew result.

This repo's own test suite doesn't cover Hebrew — the real regression gate
is `tests/test_document_parser.py` in `SysAgentsHarness`. Then tag this
repo's release.

**Tag naming, from `v0.2.5-fork.1` on: `v<anydoc upstream version>-fork.N`.**
Tags up to `v1.17.0-fork.5` carried *pdf-inspector's* version, which said
nothing about which anydoc they were. Each fork's tag now carries its own
upstream version, the rule `pdf-inspector`'s fork already follows. The
pdf-inspector tag inside a release is named next to the pin in
`Cargo.toml` and in `RTL-FIX.md`'s alignment table.

So `v0.2.5-fork.1` is **newer** than `v1.17.0-fork.5`, though it sorts
below it. Existing tags stay as they are — immutable history, still
referenced by name from `SysAgentsHarness` and this repo's install docs.

## If we ever need a newer anydoc upstream base

Move `upstream-base` to the new commit, rebase `develop` onto it.

**Resolve conflicts hunk by hunk, never by taking one side's whole file.**
At the v0.2.5 move, `git checkout --theirs Cargo.toml` silently dropped
upstream's version bump and its `zip` security update. After the rebase,
check that every line upstream added between the old and new base is
present (see SysAgentsHarness#604, Step 4).

**Expect real conflicts now.** This used to be close to free, because no
commit here touched anydoc's own code — only `Cargo.toml`, CI and docs. The
OCR dispatch changed that: `anydoc/__init__.py` and `python/pyproject.toml`
both carry fork edits, and upstream owns both files. `anydoc/ocr_clients/`
is ours alone and should not conflict.

Run the full local gate afterwards, not just the Python suite — a rebase is
exactly when a snapshot or a lockfile goes stale. Two checks it is not done
without:

- `python/tests/test_anydoc.py`, which covers the OCR dispatch's own logic
  against a mocked Azure client;
- `SysAgentsHarness`'s `tests/test_document_parser.py`, the Hebrew gate —
  this repo's suite does not cover Hebrew, and a rebase that silently drops
  either pin is exactly the failure it catches.

### Moving `develop` to the rebased line

A rebase makes new commits, so the rebased branch is not "old `develop`
plus more": it replaces `develop`. A merge would carry every patch twice
(old copies and new ones) and bring back the conflicts the rebase already
solved. This step is therefore the one allowed exception to "changes reach
`develop` through a PR".

1. **Old state:** check that the current `develop` tip already carries a
   release tag (`git tag --points-at origin/develop`). If it does, the tag
   is the backup. If it does not, tag it `archive/develop-<last tag>` first.
2. **`upstream-base`:** move it to the new upstream commit
   (`git tag -f -a upstream-base <commit>`, then
   `git push -f origin refs/tags/upstream-base`). It marks which upstream
   commit the patches sit on: `git log upstream-base..develop` lists exactly
   this fork's patches. The next update starts from it.
3. **`develop`:** force-push it to the rebased tip, with a lease on the old
   tip so nothing pushed meanwhile is overwritten:
   `git push --force-with-lease=develop:<old tip> origin <rebased tip>:refs/heads/develop`.
4. **Other branches** cut from the old `develop` stay as they are, on the
   old base. Whoever picks one up rebases it onto the new `develop` first.
5. **Anyone with a local `develop`:** `git fetch && git reset --hard origin/develop`.

Who is not affected: every consumer pins a tag (SysAgentsHarness, released
lines), and no release tag moves.

Done for the v0.2.5 move on 2026-12-01: `develop` moved from `73361b6`
(still tag `v1.17.0-fork.5`) to the rebased line; `upstream-base` moved
from `261fc25` to `v0.2.5` (`0a6a4fd`).
