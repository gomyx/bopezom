# wipuz

I wrote wipuz after the third time ssh sort in Dockerfiles broke a release; it is one Python file.

wipuz - ssh sort for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m wipuz sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
wipuz [note] instruction #1: the latest tag is mutable and breaks reproducible builds
wipuz [note] instruction #2: build arguments declared before FROM are only visible to FRO
wipuz [note] instruction #3: ADD auto-extracts local tar archives while COPY does not
wipuz [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
wipuz [note] instruction #5: a .dockerignore file controls what reaches the build context
wipuz [note] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
wipuz [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
wipuz [repair] instruction #8: build arguments declared before FROM are only visible to FRO
wipuz [note] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wipuz only handles ssh sort for Dockerfiles. Anything else is left to other tools.
