# Using gozak-xxhash-summary

This usage guide shows how to run gozak-xxhash-summary on checksums and digests, from a one-off xxhash summary check to a step in a CI job.

```sh
npx gozak-xxhash-summary input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
