# vetij

vetij is a Python utility that inspects Dockerfiles for volume summary issues and returns a precise exit code.

vetij - volume summary for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vetij sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: build arguments declared before FROM are only visible to FROM lines, while shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context.

## Sample output

```
vetij [pass] instruction #1: build arguments declared before FROM are only visible to FRO
vetij [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
vetij [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
vetij [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
vetij [repair] instruction #5: the latest tag is mutable and breaks reproducible builds
vetij [note] instruction #6: a .dockerignore file controls what reaches the build context
vetij [pass] instruction #7: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
