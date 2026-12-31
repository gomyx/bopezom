# xuruw

I wrote xuruw after the third time runtime diff in Dockerfiles broke a release; it is one Python file.

xuruw - runtime diff for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m xuruw sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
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
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
xuruw [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
xuruw [pass] instruction #2: build arguments declared before FROM are only visible to FRO
xuruw [pass] instruction #3: a .dockerignore file controls what reaches the build context
xuruw [note] instruction #4: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xuruw only handles runtime diff for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest instruction that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
