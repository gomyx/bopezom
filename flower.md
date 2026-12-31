# baqor

I wrote baqor after the third time oomkill score in Dockerfiles broke a release; it is one Python file.

baqor - oomkill score for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m baqor sample.docker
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
- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
baqor [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
baqor [repair] instruction #2: each RUN line creates a layer, so cleanup in a later line do
baqor [pass] instruction #3: build arguments declared before FROM are only visible to FRO
baqor [pass] instruction #4: a .dockerignore file controls what reaches the build context
baqor [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
baqor [note] instruction #6: the latest tag is mutable and breaks reproducible builds
baqor [note] instruction #7: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

baqor only handles oomkill score for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
