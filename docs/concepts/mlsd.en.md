<a id="page-top"></a>

<p align="right"><a href="mlsd.md#page-top"><img src="../../assets/readme/nav-ko.svg" alt="한국어" width="87" height="30"></a></p>

# How MLSD recovers data

[← Term guide](../glossary.en.md#page-top) · [CV](../profile.en.md#page-top) · [Home](../../README.en.md#page-top)

**MLSD compares observations from several symbol times to find the most likely transmitted sequence.**

A **channel** is the path a signal travels, such as board traces or a cable. A symbol can leave an effect in later observations, making a single received value ambiguous. This is [intersymbol interference (ISI)](equalization.en.md#term-isi). MLSD uses the relationship between successive observations.

## 1. Predict the response of each candidate

![Observe samples, predict candidate responses, add squared differences and choose a sequence](../../assets/concepts/mlsd-flow.svg)

For each candidate sequence, predict what the channel would deliver and compare it with the actual observations. In the example below, **a smaller sum of squared differences indicates a closer match**. [MLSE principles](https://www.mathworks.com/help/comm/ug/mlse-equalizers.html)

## 2. Compare two observations together

A **symbol** is one transmitted signal value. This illustration uses just two levels, `−1, +1`.

Assume the previous symbol is `+1` and the channel response is `current symbol + 0.5 × previous symbol`. A new `+1` therefore predicts `1.5`. Noise can change the received values; assume two observations are `(0.7,−1.5)`.

| Symbols | Prediction | Cost |
|---|---|---|
| `(+1,+1)` | `(1.5,1.5)` | 9.64 |
| `(+1,−1)` | `(1.5,−0.5)` | 1.64 |
| **`(−1,−1)`** | **`(−0.5,−1.5)`** | **1.44** |
| `(−1,+1)` | `(−0.5,0.5)` | 5.44 |

Cost is the sum of squared differences at the two times. For `(−1,−1)`, the differences are `1.2` and `0`, giving `1.2²+0²=1.44`.

For the first observation alone, `1.5` is closer to `0.7` than `−0.5`, favoring a first symbol of `+1`. Across both observations, **`(−1,−1)` provides the closer match**. Later evidence can change an earlier tentative decision.

<a id="term-research"></a>

## 3. Connect the example to PAM4 research

Each [PAM4](pam-signaling.en.md#term-pam4) symbol has four possible values, so the two previous symbols can form 16 combinations. The detector groups these histories into **states** to predict the next observation.

The detectors differ in how they calculate each candidate's accumulated error.

- **RS-ACS**, the baseline detector, adds the current error to the previous total, compares the candidates and selects paths to carry forward one symbol at a time.
- **DS-SBM**, the proposed detector, uses four states and retains two promising branches per state. It processes 32 symbols in eight parallel groups of four, then compares the costs of paths joining the groups.

The DS-SBM detector used 35.7% fewer [FPGA logic blocks (LUTs)](hardware-workflow.en.md#term-lut) than RS-ACS. [Detector resource comparison](../../projects/zcu208-pam4-dsp-portfolio/docs/validation.en.md#detector-resources)

[A-SSCC receiver architecture](../../projects/zcu208-pam4-dsp-portfolio/docs/architecture.en.md#page-top) · [RFSoC board measurements and BER](../../projects/zcu208-pam4-dsp-portfolio/docs/validation.en.md#board-measurements) · [How to read BER](measurements.en.md#term-ber)

<a id="term-metrics"></a>

<details>
<summary>Read more · States, metrics, survivors and research architectures</summary>

**MLSD** expands to Maximum-Likelihood Sequence Detection. Documentation also describes this family as **MLSE**, Maximum-Likelihood Sequence Estimation. The Viterbi algorithm efficiently compares candidate paths.

- **State:** a representation of previous symbols needed to predict observations.
- **Branch metric (BM):** mismatch cost for one candidate transition.
- **Path metric (PM):** cost accumulated along a path.
- **Survivor:** path or branch information retained for later comparisons.

**RS-MLSD** (reduced-state MLSD) groups symbol histories into fewer states to reduce hardware cost. [State count and algorithm](https://www.mathworks.com/help/comm/ref/comm.mlseequalizer-system-object.html)

**DS-SBM** (Dual-Survivor Segmented Branch Metric-Matrix) stores the costs of paths between each segment's starting and ending states in a matrix, then combines the matrices in stages. [A-SSCC design decisions](../../projects/zcu208-pam4-dsp-portfolio/docs/architecture.en.md#design-choices)

**DP-SMM** retains two paths for each matrix element connecting the same start and end states, then reevaluates costs using actual symbol history. [Journal research](https://github.com/yunjuhyeong0916-glitch/pam4-mlsd-research/blob/main/projects/dp-smm-journal/README.en.md#page-top)

</details>

[← ISI and equalization example](equalization.en.md#page-top) · [Implementing RTL on an FPGA →](hardware-workflow.en.md#page-top)

---

[← Term guide](../glossary.en.md#page-top) · [CV](../profile.en.md#page-top) · [Home](../../README.en.md#page-top) · [Back to top](#page-top)
