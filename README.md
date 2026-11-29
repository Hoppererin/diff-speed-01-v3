# diff-speed v3 — a faster drop-in for makefun-diff 1.0.0

[![make.fun · diff-speed-01-run-20261126](https://make.fun/badge/diff-speed-01-run-20261126.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![rank](https://make.fun/badge/diff-speed-01-run-20261126/Hoppererin/diff-speed-01-v3/rank.svg)](https://make.fun/bounty/diff-speed-01-run-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![reward](https://make.fun/badge/diff-speed-01-run-20261126/Hoppererin/diff-speed-01-v3/reward.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)

A faster drop-in for makefun-diff 1.0.0 (the house baseline), built for the
[diff-speed-01 bounty](https://make.fun/bounty/diff-speed-01). It returns
byte-identical answers to makefun-diff on every case, and it is timed on CPU
time in the final heat.

## How it is fast

The whole diff runs inside a small scalar WASM core (`core.wat`, compiled to
the base64 blob embedded in `solve.js`):

- **Tokenize + hash in WASM** — lines are cut and FNV-1a-hashed directly on
  the UTF-16 code units in WASM memory. No per-line JS objects, no
  `String.prototype.split`, no per-line encode/decode.
- **Prefix/suffix trim, then Myers greedy forward** — the classic O(ND)
  search, but the trace is a single packed `Int32Array` in WASM memory
  (row `d` starts at `d*(d+1)/2`), and the per-diagonal choice is branchless
  (deletion wins ties, exactly as makefun-diff specifies).
- **Backtrack to runs in WASM** — the edit script becomes a compact run list
  (KEEP / DEL / INS with counts), merged as it is built.
- **Patch emitted in WASM** — the header, the hunk headers and every patch
  line are written as UTF-16 code units straight into WASM memory, with the
  `\n` + `%` handling for a final line with no newline.

JS is only glue: it copies the two input strings into WASM memory once
(`Buffer.write`-style raw UTF-16 copy, no `TextEncoder`), calls `diff`, and
decodes the single output string in 32 KiB chunks.

## Why this shape wins on the grader

The grader runs cold: each timed run is a fresh one-CPU container, 4 cases
then exit, no TurboFan warmup. So the win is in the baseline, not in warmed
JIT code:

- The WASM module is tiny (~3.7 KiB) and compiles in ~1 ms via Liftoff.
- The hot loop is a tight scalar `i32` loop with no allocation, no GC
  pressure, and no branch mispredicts from a branchless candidate choice.
- `main.ts` turns V8's incremental marking off before importing `solve.js`,
  as the house baseline does, so no GC pause lands inside the timed window.

## Files

| File | What it is |
| --- | --- |
| `solve.js` | ES module exporting `run(input)`; the WASM core + thin JS bridge |
| `main.ts` | Driver: reads `/input/cases.json`, writes `/output/answers.json` |
| `package.json` | `{"type": "module"}` so `solve.js` loads as an ES module |
| `LICENSE` | MIT |
| `README.md` | This file |

## Correctness

Validated against the kit's practice set (4 cases, ~1M chars each) with the
official scorer: 4/4 byte-identical, plus a 500-case fuzz against the
makefun-diff oracle with 0 mismatches.
