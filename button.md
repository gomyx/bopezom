# hogov

hogov is a Python utility that inspects Dockerfiles for limits scan issues and returns a precise exit code.

hogov - limits scan for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. Build arguments declared before FROM are only visible to FROM lines. On top of that, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m hogov sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
hogov [pass] instruction #1: build arguments declared before FROM are only visible to FRO
hogov [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
hogov [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
hogov [note] instruction #4: a .dockerignore file controls what reaches the build context
hogov [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
hogov [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
hogov [note] instruction #7: build arguments declared before FROM are only visible to FRO
hogov [pass] instruction #8: the latest tag is mutable and breaks reproducible builds
hogov [repair] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
