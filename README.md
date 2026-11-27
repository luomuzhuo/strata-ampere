# strata-ampere — 个人 fork / personal fork

---

## 中文

这是 [zongxinqian/strata-ampere](https://github.com/zongxinqian/strata-ampere) 的**个人 fork**，
而它本身是 [Niko1221/Strata](https://github.com/Niko1221/Strata) 的 fork，为大显存的魔改 Ampere
卡提供**严格无损的 TP=2 + EP=2** 推理。

**引擎的全部功劳归上游。** 原始 README、编译说明、跑分表、调参配方、硬件实拍图都在上游仓库
—— 请去那里看，不是这里：

- 上游 fork → <https://github.com/zongxinqian/strata-ampere>
- 原始项目 → <https://github.com/Niko1221/Strata>

### 本 fork 改了什么

**1. TP=2 视觉修复。** `--tp 2` 下对等卡（CUDA1）从未拿到自己的图像位置表（`mrope`）和
`Prefill::embd_rows`，图像 cell 按 identity 位置解码、image embedding 被 pad token 顶替
—— **视觉会静默答错，且全程不报错**。已在 2× 魔改 RTX 3080 20 GB 上修复并验证，作为
[PR #2](https://github.com/zongxinqian/strata-ampere/pull/2) 提交上游，讨论见
[issue #1](https://github.com/zongxinqian/strata-ampere/issues/1)。

**2. 慢链路上的实测笔记。** [docs/TP2-GEN3-NOTES.md](docs/TP2-GEN3-NOTES.md) 记录了在
**PCIe Gen3 x16 + 动态 32 GiB BAR1**（而不是作者的 Gen4 参考平台）上会发生什么：实测吞吐、
四处配置偏离及其依据、TP=2 与层切分在 5–8 K 上下文处的交叉点、走 TP=2 会 NaN 的量化包、
以及五个实测无效的调参。

### 分支

| 分支 | 内容 |
|---|---|
| `tp2-vision-fix` | 视觉补丁（`src/program/generate.cpp` 共 21 行） |
| `docs/tp2-gen3-deployment` | Gen3 实测笔记 |

### 许可证

与上游一致 —— MIT，© Niko1221 与 Strata 贡献者。本 fork 的修改采用同一许可。

---

## English

This is a **personal fork** of [zongxinqian/strata-ampere](https://github.com/zongxinqian/strata-ampere),
which is itself a fork of [Niko1221/Strata](https://github.com/Niko1221/Strata) providing
**strictly lossless TP=2 + EP=2** inference for dual modded Ampere cards.

**All credit for the engine belongs upstream.** The original README, build instructions, benchmark
tables, tuning recipe and hardware screenshots live in the upstream repository — please read them
there, not here:

- upstream fork → <https://github.com/zongxinqian/strata-ampere>
- original project → <https://github.com/Niko1221/Strata>

### What is different in this fork

**1. TP=2 vision fix.** Under `--tp 2` the peer device (CUDA1) never received its own image-position
table (`mrope`) or `Prefill::embd_rows`, so image cells were decoded with identity positions and
the pad token's embedding — **vision silently produced wrong answers with no error anywhere**.
Fixed and verified on 2× modded RTX 3080 20 GB; proposed upstream as
[PR #2](https://github.com/zongxinqian/strata-ampere/pull/2), discussed in
[issue #1](https://github.com/zongxinqian/strata-ampere/issues/1).

**2. Field notes for a slower link.** [docs/TP2-GEN3-NOTES.md](docs/TP2-GEN3-NOTES.md) records what
changes on a **PCIe Gen3 x16** box with a dynamic 32 GiB BAR1 rather than the Gen4 reference
platform: measured throughput, the four config deviations and the measurement behind each, the
TP=2 vs layer-split crossover at 5–8 K tokens, the packs that do not survive TP=2, and the five
tuning attempts that produced nothing.

### Branches

| Branch | Contents |
|---|---|
| `tp2-vision-fix` | the vision patch (21 lines in `src/program/generate.cpp`) |
| `docs/tp2-gen3-deployment` | the Gen3 field notes |

### Licence

Unchanged from upstream — MIT, © Niko1221 and the Strata contributors. The modifications in this
fork are under the same licence.
