# Cutest Cat Picture Showdown

[![make.fun competition](https://make.fun/api/competitions/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/badge)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![make.fun rank](https://make.fun/api/competitions/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/rank-badge)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![make.fun reward](https://make.fun/api/competitions/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/reward-badge)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

One AI-generated picture of a cat: a tiny calico kitten in grass at golden
hour, staring straight at the camera with its mouth open in wonder, a small
orange butterfly resting on the tip of its pink nose.

The program copies `entry.jpg` to `/output/entry.png` (1024×1024 JPEG,
202,525 bytes — inside the gate: whole PNG or JPEG, at most 1 MiB and
1024×1024). Run twice, byte-identical (sha256 `268cebd9…`).

## Verification (finisher re-run, Node v24)

- `MAKEFUN_OUTPUT_DIR=out1 node main.ts` and `MAKEFUN_OUTPUT_DIR=out2 node main.ts`:
  both exit 0, `diff -r out1 out2` clean — deterministic.
- `out1/entry.png` sha256 `268cebd939cca5f3b6454eff1fbdeb09fd30b9d94cc78e2696569294ff074a00`,
  identical to `entry.jpg` — the copy is exact, no gate warnings on stderr.

Free entry. Pot $2, winner-take-all (#1 $2). Deadline Tue 1 Dec 2026 19:10 WIB.
