# xapen

xapen is a TypeScript utility that inspects measured quantities for mebibyte audit issues and returns a precise exit code.

xapen - mebibyte audit for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx xapen sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
xapen [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
xapen [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
xapen [pass] quantity #3: dimensionless ratios still need a stated base to compare
xapen [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
xapen [note] quantity #5: US customary and imperial gallons differ by about 20 percent
xapen [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
xapen [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xapen only handles mebibyte audit for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
