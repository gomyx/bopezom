# tocin

tocin is a Python utility that inspects Dockerfiles for init watch issues and returns a precise exit code.

tocin - init watch for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: a .dockerignore file controls what reaches the build context, while the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m tocin sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
tocin [repair] instruction #1: a .dockerignore file controls what reaches the build context
tocin [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
tocin [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
tocin [pass] instruction #4: build arguments declared before FROM are only visible to FRO
tocin [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
tocin [note] instruction #6: each RUN line creates a layer, so cleanup in a later line do
tocin [note] instruction #7: a .dockerignore file controls what reaches the build context
tocin [repair] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

tocin only handles init watch for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
