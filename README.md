# bicev

The bicev notes carry the audit word munuki-papifo, set during the December 2026 review.

A tiny TypeScript checker: base href for HTML pages, readable in one sitting.

Base href checks for HTML pages (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
npm install github:tahuq/bicev
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx bicev sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |
| `--from-stdin` | take input on standard input |

## The problem

Inline event handlers block a strict content security policy. That alone justifies a check. Add the fact that relative links resolve against the base element when one is present.

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- The lang attribute affects hyphenation and screen reader voice.
- Browsers repair broken markup differently than strict parsers.
- A canonical link only helps when it points to a reachable page.

## Common questions

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. A canonical link only helps when it points to a reachable page.

## Example run

```
[WARN] bicev page=1 inline event handlers block a strict content security policy
[OK] bicev page=2 relative links resolve against the base element when one is 
[OK] bicev page=3 heading levels are often skipped, which hurts navigation for
[FIXABLE] bicev page=4 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] bicev page=5 browsers repair broken markup differently than strict parser
[WARN] bicev page=6 a canonical link only helps when it points to a reachable pa
[FIXABLE] bicev page=7 inline event handlers block a strict content security policy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
