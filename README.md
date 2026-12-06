<p align="center">
  <a href="https://zuhalsicimkaradavut.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
      <img alt="Zuhal Karadavut - AI &amp; ML Systems Engineer" src="./assets/hero-light.svg" width="100%">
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

> Hi, I'm **Zuhal Karadavut** *(née Sicim)*, an AI & ML systems engineer in Germany. At work I run production **vLLM** serving on Kubernetes, build **MCP** agent tools, and maintain CI eval gates. On my own time I test things until they break and write down what actually happened. Open to AI & ML Systems roles (Remote / DE).

<table>
<tr>
<td valign="top" width="55%">

#### What I built & what surprised me

- **[tunnel-taught](https://github.com/zuhalsicim/tunnel-taught)** · **[live browser wind tunnel](https://zuhalsicimkaradavut.com/tunnel-taught/)**<br>
  2D lattice-Boltzmann wind tunnel in Python/NVIDIA Warp (`2,455M` cell updates/sec on T4) and browser WebGPU/WGSL. Tested 23 AI designers across 66 scored attempts (623 answers): 1 attempt ranked Grok 4.7 2nd, 3 attempts dropped it to 9th, and web/code tools did not beat plain text.
- **[sql-under-compression](https://github.com/zuhalsicim/sql-under-compression)** · **[release-gate](https://github.com/zuhalsicim/release-gate)**<br>
  200 eval questions made 4-bit look like noise; all 1,034 Spider queries proved a real **-3.2 pt** drop, and 4-bit somehow used *more* RAM than 5-bit due to `llama.cpp` repacking. Turned that exact sign test into `zuhalsicim/release-gate@v1`.
- **[spec-decode-under-load](https://github.com/zuhalsicim/spec-decode-under-load)**<br>
  Tested `vLLM` speculative decoding on an A100 up to 128 requests in flight. Surprise: the 0.6B draft model had the highest acceptance rate and still slowed down *every* load; EAGLE-3 hit **2.03x** at load 1 and stayed bit-exact on all 1,034 SQL prompts.
- **[int4-gemv-cuda](https://github.com/zuhalsicim/int4-gemv-cuda)**<br>
  Wrote a 4-bit CUDA decode kernel from scratch to see how close I could get to Blackwell's memory ceiling. Hit **1,289 GB/s** (3.57x over fp16 cuBLAS) with 10x lower error than PyTorch `tinygemm`; past batch 8, Tensor Cores win.
- **[tenant-guard](https://github.com/zuhalsicim/tenant-guard)** · **[sim-tools-mcp](https://github.com/zuhalsicim/sim-tools-mcp)** · **[table-aware-chunking](https://github.com/zuhalsicim/table-aware-chunking)**<br>
  Attacked my own multi-tenant FastAPI backend 252 times: app query filters leaked 108 times, PostgreSQL RLS + Keycloak leaked **0**. Also shipped a physics-gated MCP server and a chunker that stopped cutting financial tables in half.
- **[Scientia Finita](https://scientia-finita.github.io)** *(formal verification & low-level side project)*<br>
  55 constructive Lean 4 proofs of my own numerical and gating invariants (0 `sorry`), a reversible Rust SWAR automaton, and a small WebGPU lab.

</td>
<td valign="top" width="45%">

#### Merged upstream fixes

- [ggml-org/llama.cpp#33312](https://github.com/ggml-org/llama.cpp/pull/33312)<br>
  The GGUF converter silently dequantized per-channel FP8 weights and bloated output files; now it warns.
- [scipy/scipy#26906](https://github.com/scipy/scipy/pull/26906)<br>
  Fixed a 2020 `odeint` crash when `t` is empty and `full_output=True`.
- [tum-pbs/PhiFlow#219](https://github.com/tum-pbs/PhiFlow/pull/219)<br>
  Caught an RK4 stage-4 bug that dropped 4th-order fluid convergence down to 3rd order.
- [ClickHouse/mcp-clickhouse#275](https://github.com/ClickHouse/mcp-clickhouse/pull/275)<br>
  Added FastMCP Keycloak OAuth env loading with 26 tests.
- [solver-benchmark#691](https://github.com/open-energy-transition/solver-benchmark/pull/691)<br>
  Filtered out legacy reference rows that were silently corrupting solver checks.

#### Interactive labs & writing

- [Tunnel-Taught WebGPU](https://zuhalsicimkaradavut.com/tunnel-taught/) · [Scientia Finita WebGPU](https://scientia-finita.github.io)
- [GPU Inference Lab](https://huggingface.co/spaces/ZuhalSicim/gpu-inference-lab) · [Release Gate App](https://huggingface.co/spaces/ZuhalSicim/release-gate) · [1,034 Spider Answers](https://huggingface.co/spaces/ZuhalSicim/sql-under-compression-explorer)
- [Speculative Decoding on A100 & Blackwell CUDA](https://huggingface.co/blog/ZuhalSicim/speculative-decoding-under-load-a100) · [The 4-Bit Loss 200 Questions Could Not See](https://huggingface.co/blog/ZuhalSicim/4-bit-loss-200-questions-could-not-see)
- Also writing on [DEV.to](https://dev.to/zuhalsicim) · [Medium](https://medium.com/@sicimzuhal) · [Bluesky](https://bsky.app/profile/zuhalsicimkaradavut.com)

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

*Before ML systems, I co-designed an algorithm with a team in New York that uncovers hidden business processes inside 50,000 emails. [Lebenslauf (DE)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_Lebenslauf.pdf)*
