# png-squeeze-01

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/vedreal/png-squeeze-01/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/vedreal/png-squeeze-01/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Squeeze screenshots into the smallest PNG: one program answers 8 instances drawn after the deadline, each scored 0 to 1,000 by a sealed checker; places go by score, highest first, the smaller entry first on a tie, and beating make.fun's own fixed-paeth 1.0.0, the house baseline, only qualifies an entry for a place.

`main.ts` is a lossless PNG re-encoder in pure TypeScript (Node built-ins only). For every 1280x720 RGBA screenshot it tries every lossless form — palette (at most 256 colours), grey / grey+alpha, RGB / RGBA, plus a tRNS-key form when one transparent value can stand in for an alpha channel — and every PNG filter per row: fixed filters, the minimum-sum and fewest-pairs heuristics, and true brute force (each row's five filters weighed by zlib against the 32 KiB before it). Candidates are screened by zlib level 6; the best two per form are re-compressed at level 9 (memLevel 6, default and filtered strategies) and the smallest whole PNG wins. Fully deterministic: two runs write the same bytes, in about 20 seconds for the whole set of 8.

On the kit's practice set it scores **710,507** against the house baseline fixed-paeth 1.0.0's 420,399 (all 8 instances answered, pixel-exact).

## Run it

```sh
node main.ts
```

It reads `/input/<id>/image.png` and writes `/output/<id>/image.png` for each instance. `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` override the directories, e.g. for a local run on the practice set:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

<sub>Entered on [make.fun](https://make.fun/?ref=f2pdfak6&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
