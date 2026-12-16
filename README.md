# tahil

Lint-style exdate guard checks for calendar files, implemented in TypeScript with zero dependencies.

Exdate guard checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about exdate guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/tahil/releases) and [wiki](https://github.com/tahuq/tahil/wiki)

## Quick start

```sh
npx tahil sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: lines longer than 75 octets must be folded. Example two: all-day events use DATE values, not midnight date-times.

## Setup

```sh
npm install github:tahuq/tahil
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- UID collisions make clients merge unrelated events.
- Recurrence rules with time zones expand differently across DST changes.
- VTIMEZONE blocks can disagree with the current IANA rules.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken events; they are listed instead.

## Common questions

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Lines longer than 75 octets must be folded. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[FIXABLE] tahil event=1 lines longer than 75 octets must be folded
[OK] tahil event=2 all-day events use DATE values, not midnight date-times
[WARN] tahil event=3 exceptions to a recurrence are stored as separate RECURRENCE
[OK] tahil event=4 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
