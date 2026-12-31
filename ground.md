# bozij

bozij is a Python utility that inspects Dockerfiles for scratch sort issues and returns a precise exit code.

bozij - scratch sort for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

The short version: each RUN line creates a layer, so cleanup in a later line does not shrink the image. Also, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m bozij sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
bozij [note] instruction #1: each RUN line creates a layer, so cleanup in a later line do
bozij [repair] instruction #2: a .dockerignore file controls what reaches the build context
bozij [pass] instruction #3: build arguments declared before FROM are only visible to FRO
bozij [note] instruction #4: the latest tag is mutable and breaks reproducible builds
bozij [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
bozij [pass] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
bozij [pass] instruction #7: each RUN line creates a layer, so cleanup in a later line do
bozij [repair] instruction #8: a .dockerignore file controls what reaches the build context
bozij [note] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

bozij only handles scratch sort for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
