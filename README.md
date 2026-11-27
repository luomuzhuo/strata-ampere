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

### 本 fork 有什么

**1. TP=2 视觉修复。** `--tp 2` 下对等卡（CUDA1）从未拿到自己的图像位置表（`mrope`）和
`Prefill::embd_rows`，图像 cell 按 identity 位置解码、image embedding 被 pad token 顶替
—— **视觉会静默答错，且全程不报错**。已在 2× 魔改 RTX 3080 20 GB 上修复并验证，作为
[PR #2](https://github.com/zongxinqian/strata-ampere/pull/2) 提交上游，讨论见
[issue #1](https://github.com/zongxinqian/strata-ampere/issues/1)。

**2. 两台文档。**

| 文档 | 内容 |
|---|---|
| [docs/DEPLOYMENT-RECORD-2X3080-GEN3.md](docs/DEPLOYMENT-RECORD-2X3080-GEN3.md) | **完整部署记录**：硬件与软件全表、前置检查、编译参数与 `-j` 内存规则、四个产物路径、最终 config、systemd 用户单元、启动验证、实测结果与资源占用 |
| [docs/TP2-GEN3-NOTES.md](docs/TP2-GEN3-NOTES.md) | **差异笔记**：Gen3 链路的代价、decode 不是 PCIe 瓶颈的证据、TP=2 与层切分 5–8 K 交叉点、四处配置偏离的依据、走 TP2 会 NaN 的量化包、五个实测无效的调参 |

**3. 实测摘要**（PCIe Gen3 x16，2× 魔改 3080 20 GB）

| 场景 | prefill | decode |
|---|---|---|
| 117 K token 冷上下文（3 次均值） | **3,321 tok/s** | **143.6 tok/s** |
| 20 K token | 2,830–3,000 | 112–117 |
| 短问答（1–2 句进、120–140 token 出） | — | **118–136** |

两卡各 19.98 / 20.0 GB，常驻专家 12,784（6,282 + 6,502），冷启约 40 秒。
短问答的**端到端**速度（含 prefill、思考、首 token）是 39–93 tok/s，那个数与 decode 不同口径，别混着比。

### 分支

| 分支 | 内容 |
|---|---|
| `tp2-vision-fix` | 视觉补丁（`src/program/generate.cpp` 共 21 行） |
| `docs/tp2-gen3-deployment` | 上面两份文档的 PR 分支 |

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

### What is in this fork

**1. TP=2 vision fix.** Under `--tp 2` the peer device (CUDA1) never received its own image-position
table (`mrope`) or `Prefill::embd_rows`, so image cells were decoded with identity positions and
the pad token's embedding — **vision silently produced wrong answers with no error anywhere**.
Fixed and verified on 2× modded RTX 3080 20 GB; proposed upstream as
[PR #2](https://github.com/zongxinqian/strata-ampere/pull/2), discussed in
[issue #1](https://github.com/zongxinqian/strata-ampere/issues/1).

**2. Two documents.**

| Document | Contents |
|---|---|
| [docs/DEPLOYMENT-RECORD-2X3080-GEN3.md](docs/DEPLOYMENT-RECORD-2X3080-GEN3.md) | **Full deployment record**: hardware/software tables, prerequisite checks, build flags and the `-j` memory rule, the four artifact paths, the final config, the systemd user unit, startup verification, measured results and resource usage |
| [docs/TP2-GEN3-NOTES.md](docs/TP2-GEN3-NOTES.md) | **Differences from the reference platform**: what the Gen3 link costs, evidence decode is not PCIe-bound, the TP=2 vs layer-split crossover at 5–8 K, the four config deviations and why, packs that do not survive TP=2, five tuning attempts that produced nothing |

**3. Results at a glance** (PCIe Gen3 x16, 2× modded 3080 20 GB)

| Workload | prefill | decode |
|---|---|---|
| 117 K token cold context (mean of 3) | **3,321 tok/s** | **143.6 tok/s** |
| 20 K token | 2,830–3,000 | 112–117 |
| short chat (1–2 sentences in, 120–140 out) | — | **118–136** |

Both cards at 19.98 / 20.0 GB, 12,784 resident experts (6,282 + 6,502), cold start ~40 s.
Short-chat **end-to-end** throughput (including prefill, thinking and first-token latency) is
39–93 tok/s — a different measure, not comparable to the decode column.

### Branches

| Branch | Contents |
|---|---|
| `tp2-vision-fix` | the vision patch (21 lines in `src/program/generate.cpp`) |
| `docs/tp2-gen3-deployment` | the PR branch carrying the two documents above |

### Licence

Unchanged from upstream — MIT, © Niko1221 and the Strata contributors. The modifications in this
fork are under the same licence.
