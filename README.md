# png-squeeze-01 v2 — Lossless PNG Re-encoder

![Competition](https://make.fun/badge/png-squeeze-01-run-20261127.svg)
![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/dekakz/png-squeeze-01-v2-kuzu-deka/rank.svg)
![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/dekakz/png-squeeze-01-v2-kuzu-deka/reward.svg)

A lossless PNG re-encoder for 1280×720 screenshots, written in erasable-syntax
TypeScript (plain Node.js, no dependencies). It squeezes each screenshot into
the smallest PNG it can inside one 60-second wall budget for a set of 8.

## How it works

Per image: decode the stored PNG → survey the pixels (opaque / grey / colour
census) → build candidate colour shapes (palette by count, by luminance, and by
greedy colour-adjacency; grey, grey+alpha, RGB, RGBA, tRNS-key forms) → choose
a per-row filter for each shape (fixed, minimum signed sum, fewest distinct
byte pairs, and a brute-force row choice weighed by zlib over the 32 KiB
written before it) → screen every (shape, filter) pair with zlib → re-encode
the best two with this file's own optimal-parse DEFLATE (hash-chain match
search keeping best-cost, longest and second-best matches, shortest-path parse
over length-code boundaries, iterative Huffman refinement, fixed 64 KiB blocks
each parsed on its own) → write the smallest of the optimal-parse, zlib level
9, and stored versions.

Deterministic: fixed iteration counts and chain limits everywhere, no clock,
no randomness.

## Usage

```sh
node main.ts
```

Reads `/input/<id>/image.png` (or `$MAKEFUN_INPUT_DIR`) and writes
`/output/<id>/image.png` (or `$MAKEFUN_OUTPUT_DIR`).

## Practice-set result (v2)

| instance | theme | scale | v2 bytes | v2 points |
|----------|-------|-------|----------|-----------|
| i001 | flat | 13,547 | 12,496 | 89,796 |
| i002 | rich | 55,063 | 52,273 | 87,555 |
| i003 | alpha | 107,892 | 102,096 | 87,810 |
| i004 | grey | 110,521 | 101,999 | 89,759 |
| i005 | flat | 18,669 | 16,552 | 92,781 |
| i006 | rich | 185,295 | 172,543 | 89,068 |
| i007 | alpha | 64,285 | 60,890 | 87,734 |
| i008 | grey | 26,807 | 24,594 | 90,212 |
| **Total** | | | **543,443** | **714,715** |

v1 scored 716,147; the paid cut is ~805,891. v2 is essentially tied with v1
and does not reach the paid cut — see REPORT-v2.md for the honest assessment.
