# strata-ampere — personal fork

This is a **personal fork** of [zongxinqian/strata-ampere](https://github.com/zongxinqian/strata-ampere),
which is itself a fork of [Niko1221/Strata](https://github.com/Niko1221/Strata) providing
**strictly lossless TP=2 + EP=2** inference for dual modded Ampere cards.

**All credit for the engine belongs upstream.** The original README, build instructions, benchmark
tables, tuning recipe and hardware screenshots live in the upstream repository — please read them
there, not here:

- upstream fork → <https://github.com/zongxinqian/strata-ampere>
- original project → <https://github.com/Niko1221/Strata>

## What is different in this fork

**1. TP=2 vision fix.** Under `--tp 2` the peer device never received its own image-position table
(`mrope`) or `Prefill::embd_rows`, so image cells were decoded with identity positions and the pad
token's embedding — vision silently produced wrong answers with no error. Fixed and verified on
2× modded RTX 3080 20 GB; proposed upstream as
[PR #2](https://github.com/zongxinqian/strata-ampere/pull/2), discussed in
[issue #1](https://github.com/zongxinqian/strata-ampere/issues/1).

**2. Field notes for a slower link.** [docs/TP2-GEN3-NOTES.md](docs/TP2-GEN3-NOTES.md) records what
changes on a **PCIe Gen3 x16** box with a dynamic 32 GiB BAR1 rather than the Gen4 reference
platform: measured throughput, the four config deviations and the measurement behind each, the
TP=2 vs layer-split crossover at 5–8 K tokens, the packs that do not survive TP=2, and the five
tuning attempts that produced nothing.

## Branches

| Branch | Contents |
|---|---|
| `tp2-vision-fix` | the vision patch (21 lines in `src/program/generate.cpp`) |
| `docs/tp2-gen3-deployment` | the Gen3 field notes |

## Licence

Unchanged from upstream — MIT, © Niko1221 and the Strata contributors. The modifications in this
fork are under the same licence.
