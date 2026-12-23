# shrapnel (Blast Radius)

Coverage-guided test selection for SQLGlot patches, built for the RWX Blast Radius track of the Builders Buildathon.

Result: #192 of 437 teams in the Blast Radius track.

## Problem

Given a patch to the SQLGlot codebase at a pinned revision, the scorer must run a set of tests that catches the change without running the whole test suite. Running everything is slow, and running too little misses regressions. The scoring container is built for linux/amd64 and runs with no network access.

## Approach

shrapnel answers the question "which tests does this patch touch?" using coverage evidence recorded from the pinned revision, not by guessing from file names.

The work is split into two phases:

1. Offline map building. Coverage and usage data for the pinned SQLGlot commit are recorded once and stored in `maps/`.
2. Per-patch selection at scoring time. The selector reads a patch, works out which statements and classes it changes, looks those up in the stored map, and writes a schedule of tests to run.

The runtime uses only the Python standard library.

## Architecture

### Phase 1: map building (`tools/`, run offline)

- Per-test line coverage is recorded with `sys.monitoring`. Each test runs in its own forked process so that caches filled by earlier tests cannot hide lines. Test process pools run inline and are recorded the same way, and child Python processes are included.
- Per-task coverage is recorded for large fixture-driven tests such as the TPC-DS and simplify suites.
- Class usage records which SQLGlot classes each test uses, taken from the method resolution order of each `self` or `cls` a method runs with.
- Attribute reads record which lines read each class attribute.
- Data files record which files each test opens.
- CPU cost records each test's in-process runtime.

`tools/cmp_plugin.py` also records historical comparison operands. These are kept for offline experiments only and are not used by the selector.

### Phase 2: selection at scoring time (`blast.py`, `selector.py`)

1. `blast.py` applies the patch in pure Python and compares the old and new ASTs. Comment-only edits drop out at this step.
2. Each changed statement is mapped to the tests that execute it.
3. Changes to a class body go to tests that use that class and also read the changed attribute. If the attribute is read at import time, the selector falls back to every user of the class.
4. `tools/build_calls.py` distinguishes a lambda or closure being defined from its body being invoked. For a boolean required-argument edit, it tracks validation of that expression class. Tests without a call profile keep broader coverage.
5. `selector.py` compares up to eight worker counts in whole milliseconds, balances load across workers, and adds extra tests only within the spare capacity of the best schedule.

### Selector and test execution

The selector does not execute or import patched code. It reads the patch and the stored map, then emits a schedule. The container's entry point is `selector.py`, and the final version runs the scheduled tests against the patched SQLGlot code. This repository contains the selector and the maps. The Dockerfile builds the image with the pinned SQLGlot commit, compiles the bytecode, and mounts only the patches and the test manifest at runtime.

Fallback behaviour: unsupported patch formats, syntax errors, and analysis exceptions schedule the full test inventory. The selector never silently drops tests it cannot analyse.

### Limitations

The map is a line-candidate profile. It does not certify caught exceptions, skipped tests, or the effects of overloaded equality, so a test can be missed in those cases. `PROGRESS.md` records the measurements and validation limits.

## Build and reproduction

Build the scoring image for linux/amd64:

```sh
docker build --platform linux/amd64 -t blast-radius .
```

Rebuild the coverage maps from a SQLGlot checkout (this requires Docker, and the checkout must be at the pinned commit):

```sh
docker build --platform linux/amd64 -t br-map -f tools/Dockerfile.map .
docker run --rm --platform linux/amd64 -e SKIP_INTEGRATION=0 \
  -e PYTHONPATH=/src:/tools:/tools/child -e MAP_ROOT=/src -e MAP_OUT=/out \
  -v "$PWD/../sqlglot-src":/src -v "$PWD/tools":/tools:ro -v "$PWD/../mapout":/out -w /src \
  br-map python -m pytest -q -p map_plugin -p no:cacheprovider -n 8 tests
python3 tools/build_map.py ../mapout sample/tests.json maps/map.json.gz ../sqlglot-src
```

Score the 30 sample commits locally:

```sh
make sample
```

For the call-profile build from a clean pinned Git archive, see `tools/build_calls.py`. For measurements and validation limits, see `PROGRESS.md`.

## Licence

shrapnel is released under the MIT licence (`LICENSE`).
