# AI capacity, AI units and training plans (aic)

Started 2026-12-27 from the user's asks. The aim: know what this isle can train and run alone and clustered, what
renting or buying more would add, all in the same units. Use PyTorch on whatever GPU a device has.

State: everything below is BUILT on local branches and NOT pushed. It needs a release (110+) carrying the analyses
before the live core answers.

| Repo | Branch | Note |
|---|---|---|
| framework | `pol/ai-capacity` | worktree fw-109 |
| polari-cli | `pol/resources-accelerators` | |
| polari-torch-tools | `pol/torch-backends` | |

## The user's rules (2026-12-27 / 28)

- "Core AI maximum" (one computer alone) and "cluster equivalent" (devices together) are different capabilities,
  never one summed number. Training, fine-tuning and running are judged apart, each with its own clustering.
- Units are deterministic and coherent across CPU, GPU and ASIC, and stated in parameters:
  - ATU = 1e18 parameter-tokens trained.
  - AFTU = 1e18 base-parameter-tokens of QLoRA fine-tuning. The user named this unit.
  - AIU = 1e15 parameter-tokens decoded at int4.
- CUDA and ROCm at the same memory are different speeds. Achieved efficiency is per backend and stack: tuned or
  stock, published or prior, and an ASIC must state its own.
- Durations:
  - Over 24 h, read in days.
  - Training to a stated size or budget: over 7 days read in weeks, and over 5 weeks in "months continuous".
- Plans carry a 1.2x buffer on the bare minimum.
- Every verdict is on two axes:
  - FEASIBLE: at all, given any time. Can it hold the model?
  - PRACTICAL: within practical_days (default 14) and the limits. For running, at least min_tokens_per_s.
  - Example: 100M on old clustered computers is feasible but impractical.
- Fine-tuning is a third tracked verdict.
- The memory ladder has rungs at 6, 8, 12, 16, 24, 32, 48, 64 and 96 GB.

## Built

| Step | What | Where |
|---|---|---|
| aic-1/2 | NodeComputeReading; core AI maximum and cluster equivalent for training (replicated / sharded) and running (replicas / pipeline / tensor parallel) | custom/ai_capacity.py |
| accel | which PyTorch backend a device can run (cu130, cu126, rocm, xpu, cpu); one torch-engines image per backend | backends.json, `pol resources accelerators` |
| aic-4 | ComputeOffer rows with sources; rent or buy against a need | custom/compute_offers.py, `pol resources compare` |
| aic-5 | ATU / AIU (+ AFTU), STACKS efficiencies (cited) | custom/ai_units.py |
| aic-6 | TrainingPlan rows: TRAIN / FINE-TUNE / RUN verdicts, buffer, cost, limits | custom/training_plan.py, `pol resources train-plan` |
| aic-7 | the memory ladder; a cited card on every rung | `pol resources rungs` |
| clusters | `--count N --link-gbps G` (N copies) and `--on cluster:offer:a*2,offer:b,benchmark:box` (different members) | training_plan.members_efficiency |
| aic-8 | torch-engines POST /benchmark; AcceleratorBenchmark rows; plans `--on benchmark:<node>` with MEASURED rates | torch_benchmark.py, custom/benchmarks.py, `pol resources benchmark` |
| tiers | the standard self-hosted tiers as TrainingPlan rows (tier-*) | compute_offers_seed.SEED_TRAINING_PLANS |
| local SGD | `--sync-every H`: a sync every H steps, the network / H (convergence cost said, not priced) | plans and ladder |
| collective | torch worker POST /collective: a gloo all-reduce between workers, bus bandwidth (off unless TORCH_ALLOW_COLLECTIVE=1); plans take `--link-efficiency` | torch_benchmark.collective |
| hosts | refurbished Lenovo P520 $424.95 (900 W, 295 W a card) for the cards that need a host; an AM5 build (~$770, estimate) for Arc (Resizable BAR); the ladder names the cheapest added cost per rung | compute_offers_seed |
| hours caution | a need in hours says an hour of a slow card is not an hour of a fast one, and names the cheapest per ATU | compute_offers.compare |
| graded practical | practical (within practical_days) / practical-slow (to slow_factor x it, default 2) / impractical; the user's max_days / max_usd stay hard | training_plan._judge |
| trade-off | a plan not plainly practical: the same job on every offer at 1/2/4 copies; the time-cost frontier (to own: bought only; rentals apart, nothing kept), what dominates it, the cheapest practical and what it saves; `--usd-per-day` weighs cost against days | training_plan.trade_offs |
| network tiers | 2.5 / 5 / 10 / 20 (bonded) / 25 / 40 / 50 / 100 Gb/s priced: card + cable each, direct for two, the smallest switch for more (asking prices 2026-12-28, unconfirmed) | training_plan.NETWORK_TIERS |

Cluster cost model (the same collectives as ai-capacity, no overlap assumed):

- **Data parallel** when every member holds the model. A ring all-reduce of the fp32 gradients, 2(n-1)/n x 4P
  bytes a member, once per optimiser step of 0.5M tokens. The batch is split by speed.
- **Sharded (ZeRO-3)** otherwise, with equal shards, so it holds n x the smallest member. Each micro-batch of
  16K tokens a member costs 3 x 2P x (n-1)/n bytes.
- The link runs at 0.9 of its rate.

Corrections made 2026-12-28, from NVIDIA's whitepapers:

- Dense BF16 with FP32 accumulate is 512 FLOP/SM/clock on GeForce and 1024 on RTX PRO.

| Card | Was | Now | Note |
|---|---|---|---|
| RTX 3090 | 35.6 | 71.2 | 35.6 is its FP32 / TF32 rate |
| RTX 5060 Ti | 23.7 | 47.4 | |
| RTX PRO 4000 SFF and the GEX45 built on it | 47.9 | ~96.3 | derived as 770 AI TOPS / 8 |

Proved live 2026-12-27: the CPU image on pol-core, capped at 2 CPUs and 3 GB.

| Measurement | Result | Prior it replaces |
|---|---|---|
| matmul | 0.146 TFLOP/s | |
| training step | 0.555 of the matmul | 0.5 |
| fine-tune | 1.7 AFTU per ATU | 1.5 |

The gloo all-reduce probe ran live the same night. Two workers on one host (1 CPU each) reached 10.0 Gb/s of bus
bandwidth over the Docker bridge. That is gloo's own ceiling, not a NIC's.

GPU images are not built yet: no device here has a usable GPU.

## The standard tiers (seeded as plans; verdicts come from the estimate)

| Tier | Where | Train from scratch | Notes |
|---|---|---|---|
| 1M, 10M | any computer, or a few clustered | practical | |
| 100M | a few normal computers clustered | feasible, impractical (~1.4 months) | |
| 100M | one GPU of 6 GB+ | practical (~1-3 days) | |
| 500M | one 24 GB card | practical at 30 days (~2 weeks on a used 3090) | 12 GB+ holds it |
| 1B | one 32 GB+ card | ~4 weeks (Radeon AI PRO R9700, $1,299) | or rent (~4 days on one MI325X) |
| 1B | a home cluster of consumer cards | not practical | the network eats the step |
| 7B+ | one 24 GB card | infeasible to train | FINE-TUNE practically (QLoRA) |

## Cross-vendor training (the user's question: CUDA + ROCm + Intel + CPU on one model)

Feasible, with limits:

- **Collectives.** NCCL (NVIDIA) and RCCL (AMD) do not interoperate, and oneCCL (Intel) is separate again. A job
  spanning vendors uses torch.distributed's **gloo** backend: gradients copied to host memory, all-reduced over
  TCP, copied back. Every member runs the same model code and dtype (bf16 where every backend has it, else fp32).
- **Data parallel only, in practice.** Sharding across vendors (FSDP over gloo) is possible but pays the host
  copies on every gather. The plan treats a cross-vendor cluster with the same collective volumes. Gloo's host
  copies make the real figure worse, by an amount not yet measured.
- **Make the network matter less.** Local SGD / DiLoCo-style training syncs every H steps instead of every step
  (ai-capacity's `sync_every` knob already models this for the isle). It cuts the traffic by H at some cost in
  convergence (Lin et al. 2020, "Don't use large mini-batches, use local SGD"; Douillard et al. 2023, DiLoCo). On
  home Ethernet this is the way a mixed cluster earns its keep.
- **Batch split by speed.** Members take micro-batches in proportion to their measured rate (an AcceleratorBenchmark
  row each), so the slow card does not stall the fast one. The plan already assumes this.

Next steps, all owed:

1. Done: the gloo probe (`POST /collective`) and `--link-efficiency`.
2. Done: `--sync-every` in plans and the ladder.
3. Owed: a worked example once a second machine has a GPU. Run /collective across two real machines over the real
   link.

## Owed / open

- GPU images (cu130 / rocm / xpu) built and benchmarked live when a GPU device exists.
- aic-3: MuJoCo simulation-throughput rows (isle's proposed shape). Waiting on the user.
- Hosts for 575-600 W cards (RTX 5090, PRO 6000) are unpriced: a 1000-1200 W ATX build.
- The 10 GbE parts are cited but not yet in the cost model:
  - used ConnectX-3 NIC, about $26
  - MikroTik CRS305, $122.95 (plus DACs, unpriced)
  - QNAP QSW-2104-2T, $119
- Release 108 / 109 are waiting on the user (the isle is on 107).
- Release 110 carries all of this; then `pol resources compute --record` and `benchmark --record` on each device.

## The user's ruling, 2026-12-28: practical weighs cost and time

The user's words: "being just over the 2 week cap should not make it impractical suddenly when it is half the cost, we
should be weighing factors like cost and time". As built:
- Practicality is graded, not a cliff.
- The time-cost frontier is shown, not one weight chosen for the user.
- A day rate weighs cost against days only when the user gives one.
- Rentals are compared apart from owned options: a rental is cheaper for one job and leaves nothing behind.

At 1B from scratch on 4 cards (estimates):

| Link | 4x R9700, sync every 8 steps | 4x 3090, sync every 8 steps |
|---|---|---|
| 1 Gb/s | 1.54 weeks | 2.59 weeks |
| 10 Gb/s | 1.09 weeks | 2.14 weeks |
| 25 Gb/s | 1.06 weeks | 2.11 weeks |

Past 10 Gb/s, faster links buy hours, not days. Also at four machines:
- the 10 Gb/s network ($283, SFP+) is cheaper than the 5 Gb/s one ($292);
- 25 Gb/s costs about $1,017 (the switch).

## Measured: the first two-machine gloo probe, 2026-12-28 (pol-core ↔ isle-core over WiFi)

Both workers ran `--network host`, 2 CPUs / 2 GB each, niced. They were stopped afterwards; the image stays on
isle-core.

| What | Result |
|---|---|
| Rate WiFi reports, isle-core (2.4 GHz MCS7, the slower side) | 72 Mb/s |
| Rate WiFi reports, pol-core | 390 Mb/s |
| Plain TCP, pol-core → isle-core | 41.5 Mb/s |
| Plain TCP, isle-core → pol-core | 30.1 Mb/s |
| gloo all-reduce, 8 MB, 5 runs | 18–19 Mb/s bus bandwidth |

What it shows:
- The cross-machine path works.
- WiFi is half-duplex and shared: an all-reduce sends both ways at once, so it gets about half of one-way TCP.
- That is about 0.26 of the rate WiFi reports. The plan's default of 0.9 is a full-duplex wired assumption.
- For WiFi, plan with `--link-efficiency 0.26`.
- Owed: a wired probe once two machines share a cable or switch.


## aic-9 as built, 2026-12-28/29: the training-plans screen

- Page `resources/training` (DisplayDefinition `resources-training`, seeded from `resources_page.py`): the plans table
  (click one; Evaluate runs `resources-run-training-plan-evaluate`), a "Save a plan" door-form, What it comes to,
  The trade-off, a time-against-cost dot graph (GraphDefinition `resources-training-trade-off`) and Every option.
- Evaluate writes one `TrainingPlanEvaluation` and one `TrainingPlanOption` per trade-off option (older ones of that
  plan marked `is_current=False`). Selftest 24/24; training_plan 117/117.
- Tested live (backend gated to `POLARI_MODULES=resources` on sqlite, boots in ~2 min; the full module set took 30+
  min in the polServer tree insert - owed): Evaluate on `example-1b-four-used-3090s` gave practical-slow, 2.14 weeks,
  $8,659, dominated to own by 2x R9700, 38 options.
- The graph was empty live: `named-graph-panel` without a `dataPath` (a fallback no seeded page had used) passed the
  CRUDE envelope whole. Every class-backed read now goes through one parser (`crude-rows.ts`, moved from
  `embeddedGraph`); a real-renderer spec draws one dot per row. Dashboard + graph specs 318/318.
