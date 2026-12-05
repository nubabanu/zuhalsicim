<p align="center">
  <a href="https://zuhalsicimkaradavut.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg?v=2">
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg?v=2">
      <img alt="Zuhal Karadavut - AI &amp; ML Systems Engineer" src="./assets/header-light.svg?v=2" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://zuhalsicimkaradavut.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/site-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/site-light.svg"><img alt="zuhalsicimkaradavut.com" src="./assets/links/site-light.svg" height="25"></picture></a>
  <a href="https://zuhalsicimkaradavut.com/Zuhal_Karadavut_CV.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/cv-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/cv-light.svg"><img alt="CV (EN)" src="./assets/links/cv-light.svg" height="25"></picture></a>
  <a href="https://huggingface.co/ZuhalSicim"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/hf-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/hf-light.svg"><img alt="Hugging Face" src="./assets/links/hf-light.svg" height="25"></picture></a>
  <a href="https://x.com/zuhalsicim"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/x-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/x-light.svg"><img alt="@zuhalsicim on X" src="./assets/links/x-light.svg" height="25"></picture></a>
  <a href="https://www.linkedin.com/in/zuhal-sicim-70908b167"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/linkedin-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/linkedin-light.svg"><img alt="LinkedIn" src="./assets/links/linkedin-light.svg" height="25"></picture></a>
  <a href="https://orcid.org/0009-0008-0228-3282"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/orcid-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/orcid-light.svg"><img alt="ORCID" src="./assets/links/orcid-light.svg" height="25"></picture></a>
  <a href="https://pypi.org/user/zuhalsicim/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/pypi-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/pypi-light.svg"><img alt="PyPI" src="./assets/links/pypi-light.svg" height="25"></picture></a>
  <a href="https://github.com/marketplace/actions/release-gate-for-model-evals"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/marketplace-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/marketplace-light.svg"><img alt="GitHub Action" src="./assets/links/marketplace-light.svg" height="25"></picture></a>
</p>

> **Zuhal Karadavut** *(née Sicim)*: AI & ML Systems Engineer in Germany building production **vLLM** serving, custom **CUDA** decode kernels, statistical CI eval gates (`release-gate`), and physics-grounded **MCP** tools. Merged upstream fixes in **llama.cpp**, **SciPy**, **PhiFlow**, **ClickHouse**, and **solver-benchmark**. Open to AI & ML Systems roles (Remote / DE).

<table>
<tr>
<td valign="top" width="54%">

#### What I measure & build

- **[int4-gemv-cuda](https://github.com/zuhalsicim/int4-gemv-cuda)**<br>
  Hand-written 4-bit CUDA decode kernel: **1,289 GB/s** (**3.57x** over fp16 cuBLAS) on RTX PRO 6000 Blackwell and **199 GB/s** on Tesla T4; 10x lower error than PyTorch `tinygemm`.
- **[spec-decode-under-load](https://github.com/zuhalsicim/spec-decode-under-load)**<br>
  82 A100-40GB `vLLM` runs on Qwen3-8B: EAGLE-3 hits **2.03x** at c1 and pays up to 112 in flight; `VLLM_BATCH_INVARIANT=1` gives **1,034/1,034** exact SQL parity.
- **[sql-under-compression](https://github.com/zuhalsicim/sql-under-compression)** · **[release-gate](https://github.com/zuhalsicim/release-gate)**<br>
  4-bit costs **-3.2 pts** across 1,034 Spider queries (p < 0.001, missed at n=200) and uses more RAM than 5-bit (2.03 vs 1.56 GB). Shipped as `zuhalsicim/release-gate@v1`.
- **[Scientia Finita](https://scientia-finita.github.io)** ([DOI](https://doi.org/10.5281/zenodo.24733979))<br>
  55 Lean 4 theorems (0 sorry), **182.11 Gcells/s** Rust SWAR, **251.1 GB/s** (3.69x) Llama-70B int4 on L4, 60 FPS WebGPU lab & 8-page monograph.
- **[sim-tools-mcp](https://github.com/zuhalsicim/sim-tools-mcp)** · **[tenant-guard](https://github.com/zuhalsicim/tenant-guard)** · **[table-aware-chunking](https://github.com/zuhalsicim/table-aware-chunking)**<br>
  **0 / 694** unsafe surrogate calls leaked over MCP; **0 / 252** cross-tenant leaks with PostgreSQL RLS + Keycloak (0.607 ms p50); **+11.7** Recall@5 on FinQA tables.

</td>
<td valign="top" width="46%">

#### Merged upstream fixes

- [ggml-org/llama.cpp#33312](https://github.com/ggml-org/llama.cpp/pull/33312)<br>
  Warn when GGUF converter silently dequantizes per-channel FP8 weights
- [scipy/scipy#26906](https://github.com/scipy/scipy/pull/26906)<br>
  Fix 2020 `odeint` crash on empty `t` with `full_output=True`
- [tum-pbs/PhiFlow#219](https://github.com/tum-pbs/PhiFlow/pull/219)<br>
  Fix RK4 stage-4 bug restoring 4th-order fluid convergence (3.05 to 4.06)
- [ClickHouse/mcp-clickhouse#275](https://github.com/ClickHouse/mcp-clickhouse/pull/275)<br>
  FastMCP Keycloak OAuth env loader + 26 tests
- [solver-benchmark#691](https://github.com/open-energy-transition/solver-benchmark/pull/691)<br>
  Filter legacy reference rows corrupting solver checks

#### Interactive labs & writing

- [GPU Inference Lab](https://huggingface.co/spaces/ZuhalSicim/gpu-inference-lab) · [Release Gate App](https://huggingface.co/spaces/ZuhalSicim/release-gate)
- [1,034 Spider Answers](https://huggingface.co/spaces/ZuhalSicim/sql-under-compression-explorer) · [Scientia Finita WebGPU](https://scientia-finita.github.io)
- [Speculative Decoding on A100 & Blackwell CUDA](https://huggingface.co/blog/ZuhalSicim/speculative-decoding-under-load-a100)
- [The 4-Bit Loss 200 Questions Could Not See](https://huggingface.co/blog/ZuhalSicim/4-bit-loss-200-questions-could-not-see)

</td>
</tr>
</table>

<details>
<summary><b>Open upstream PRs in review (14) &amp; full project index</b></summary>

#### Open upstream PRs
- [ggml-org/llama.cpp#33624](https://github.com/ggml-org/llama.cpp/pull/33624): circular `GGML_OP_PAD` `wrap_around` negative/OOB index fix across CUDA, CPU, Vulkan, Metal and WebGPU
- [NVIDIA/warp#2485](https://github.com/NVIDIA/warp/pull/2485) & [#2504](https://github.com/NVIDIA/warp/pull/2504): CUDA graph-capturable fixed-step iterative refinement in `KrylovSolve`, and `u`-suffixed `wp::uint32` literal codegen
- [huggingface/transformers#51462](https://github.com/huggingface/transformers/pull/51462): bit-exact MXFP4 GGUF block dequantizer so `MXFP4_MOE` files load in Transformers
- [vllm-project/vllm#70680](https://github.com/vllm-project/vllm/pull/70680): compute fused-collective speedups against the fastest measured baseline
- [PrimeIntellect-ai/verifiers#3331](https://github.com/PrimeIntellect-ai/verifiers/pull/3331): validate `routed_experts` shape and router bounds atomically before mutating `trace.nodes`
- [supabase/mcp#676](https://github.com/supabase/mcp/pull/676): avoid double JSON-encoding `execute_sql` results in `mcp-server-supabase`
- [PrunaAI/pruna#805](https://github.com/PrunaAI/pruna/pull/805) & [#807](https://github.com/PrunaAI/pruna/pull/807): `set_to_eval` on `llama.cpp` models and diffusers generator drift across A/A passes
- [langfuse/langfuse-python#2175](https://github.com/langfuse/langfuse-python/pull/2175) & [#2176](https://github.com/langfuse/langfuse-python/pull/2176): child span exception handling and deterministic metric ordering in `ExperimentResult.format()`
- [restatedev/sdk-python#327](https://github.com/restatedev/sdk-python/pull/327), [prefix-dev/parselmouth#105](https://github.com/prefix-dev/parselmouth/pull/105), [unikraft/kraftkit#2993](https://github.com/unikraft/kraftkit/pull/2993)

#### More empirical repos
- **GPU & simulation:** [gpu-fleet-scheduling](https://github.com/zuhalsicim/gpu-fleet-scheduling) (6,742-GPU Alibaba trace replay & speedup calibration), [cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate) (1,266x neural FVM surrogate + physics gate), [mixed-precision-stencils](https://github.com/zuhalsicim/mixed-precision-stencils) (float32 84.5% update drop on 288 K offset), [warp-mixed-precision](https://github.com/zuhalsicim/warp-mixed-precision)
- **Evals, RAG & agents:** [how-many-questions](https://github.com/zuhalsicim/how-many-questions) ([DOI](https://doi.org/10.5281/zenodo.24711636)), [resumable-eval](https://github.com/zuhalsicim/resumable-eval) (Temporal SIGKILL-safe evals), [retrieval-model-choice](https://github.com/zuhalsicim/retrieval-model-choice), [masking-roundtrip](https://github.com/zuhalsicim/masking-roundtrip), [mailbox-env](https://github.com/zuhalsicim/mailbox-env), [Text-2-SQL](https://github.com/zuhalsicim/Text-2-SQL) (B.Sc. thesis on MIMIC-IV)
- **Physics & quantum:** [differentiable-optics](https://github.com/zuhalsicim/differentiable-optics) (JAX angular-spectrum wave optics, 0.0735 vs 0.196 RMS), [quantum-vs-classical](https://github.com/zuhalsicim/quantum-vs-classical), [cancel-before-synthesis](https://github.com/zuhalsicim/cancel-before-synthesis), [battery-fade-explorer](https://github.com/zuhalsicim/battery-fade-explorer)

</details>

*I work in CS because the frontier of physics and science increasingly runs on compute, kernels, and verifiable software. Before ML systems, I co-designed an algorithm with a team in New York that uncovers hidden business processes inside 50,000 emails. [Lebenslauf (DE)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_Lebenslauf.pdf)*
