# bicev usage

A tiny TypeScript checker: base href for HTML pages, readable in one sitting.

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
