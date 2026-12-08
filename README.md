<p align="center">
  <a href="https://zuhalsicimkaradavut.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
      <img alt="Zuhal Karadavut: Scientific Computing, Numerical Solvers, Formal Verification" src="./assets/hero-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://zuhalsicimkaradavut.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/site-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/site-light.svg"><img alt="zuhalsicimkaradavut.com" src="./assets/links/site-light.svg" height="25"></picture></a>
  <a href="https://zuhalsicimkaradavut.com/Zuhal_Karadavut_CV.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/cv-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/cv-light.svg"><img alt="CV (EN)" src="./assets/links/cv-light.svg" height="25"></picture></a>
  <a href="https://huggingface.co/ZuhalSicim"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/hf-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/hf-light.svg"><img alt="Hugging Face" src="./assets/links/hf-light.svg" height="25"></picture></a>
  <a href="https://x.com/zuhalsicim"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/x-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/x-light.svg"><img alt="@zuhalsicim on X" src="./assets/links/x-light.svg" height="25"></picture></a>
  <a href="https://bsky.app/profile/zuhalsicimkaradavut.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/bluesky-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/bluesky-light.svg"><img alt="Bluesky" src="./assets/links/bluesky-light.svg" height="25"></picture></a>
  <a href="https://www.linkedin.com/in/zuhal-sicim-70908b167"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/linkedin-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/linkedin-light.svg"><img alt="LinkedIn" src="./assets/links/linkedin-light.svg" height="25"></picture></a>
  <a href="https://orcid.org/0009-0008-0228-3282"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/orcid-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/orcid-light.svg"><img alt="ORCID" src="./assets/links/orcid-light.svg" height="25"></picture></a>
  <a href="https://pypi.org/user/zuhalsicim/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/pypi-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/pypi-light.svg"><img alt="PyPI" src="./assets/links/pypi-light.svg" height="25"></picture></a>
  <a href="https://github.com/marketplace/actions/release-gate-for-model-evals"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/marketplace-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/marketplace-light.svg"><img alt="GitHub Action" src="./assets/links/marketplace-light.svg" height="25"></picture></a>
</p>

> I am a computer scientist and software engineer in Germany. I like problems with elegant solutions, and I have always liked physics, science, and formal reasoning. I want my work to actually matter for people. When I am not working, I spend time with cinema, art, and good deduction puzzles. I care a lot about working with kind, thoughtful people who respect good ideas and take the work seriously.

<table>
<tr>
<td valign="top" width="55%">

#### Selected work

- **[tunnel-taught](https://github.com/zuhalsicim/tunnel-taught)** ([DOI](https://doi.org/10.5281/zenodo.24893080)) · **[live browser wind tunnel](https://zuhalsicimkaradavut.com/tunnel-taught/)** · **[trained model](https://huggingface.co/ZuhalSicim/tunnel-taught-lfm3-designer)** · **[try the designer](https://huggingface.co/spaces/ZuhalSicim/tunnel-taught-designer-demo)** · **[open leaderboard](https://huggingface.co/spaces/ZuhalSicim/tunnel-taught-board)**<br>
  A GPU wind tunnel (lattice Boltzmann on NVIDIA Warp and WebGPU, compared with the Schaefer and Turek benchmark) that grades AI models on a drag design exam. I trained LFM3-1.7B with SFT and GRPO on the simulated drag alone: median drag 1.103 over 10 attempts, the lowest of 32 AI designers on the board (best frontier model 1.105, bare cargo 1.509), for USD 5.82 of paid compute.
- **[Scientia Finita](https://scientia-finita.github.io)** ([DOI](https://doi.org/10.5281/zenodo.24733980)) · **[GitHub org](https://github.com/Scientia-finita)**<br>
  Paired constructive Lean 4 proofs with a bit-parallel Rust engine and WebGPU renderer for a discrete dynamical system.
- **[mixed-precision-stencils](https://github.com/zuhalsicim/mixed-precision-stencils)** ([DOI](https://doi.org/10.5281/zenodo.24948705)) · **[warp-mixed-precision](https://github.com/zuhalsicim/warp-mixed-precision)**<br>
  Isolated a floating-point failure mode in a diffusion stencil on a 288 K background where float32 precision silently dropped most small state updates, and implemented fixed-step iterative refinement for NVIDIA Warp Krylov solves.
- **[cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate)** ([DOI](https://doi.org/10.5281/zenodo.24948715)) · **[sim-tools-mcp](https://github.com/zuhalsicim/sim-tools-mcp)**<br>
  Built a neural thermal surrogate with a physics gate that catches quantized models failing physics checks after standard error metrics pass.
- **[differentiable-optics](https://github.com/zuhalsicim/differentiable-optics)** ([DOI](https://doi.org/10.5281/zenodo.24948713)) · **[sparse-tomography-lab](https://github.com/zuhalsicim/sparse-tomography-lab)** ([DOI](https://doi.org/10.5281/zenodo.24948707)) · **[live Space](https://huggingface.co/spaces/ZuhalSicim/sparse-tomography-lab)**<br>
  Built a JAX wave-optics simulator optimizing phase masks with exact gradients, and a sparse-angle 2D tomography lab showing a measurement-consistency gate catching defect erasure in a learned reconstructor.
- **[lean4-sql-rewrite-guard](https://github.com/zuhalsicim/lean4-sql-rewrite-guard)** ([DOI](https://doi.org/10.5281/zenodo.24948711)) · **[tenant-guard](https://github.com/zuhalsicim/tenant-guard)** · **[Text-2-SQL](https://github.com/zuhalsicim/Text-2-SQL)**<br>
  Machine-checked Lean 4 proofs and a SQLite schema gate for SQL three-valued logic rewrites and PostgreSQL row-level security isolation, alongside a B.Sc. thesis on clinical text-to-SQL over MIMIC-IV.

</td>
<td valign="top" width="45%">

#### Merged upstream fixes

- [scipy/scipy#26906](https://github.com/scipy/scipy/pull/26906)<br>
  Fixed a long-standing `odeint` crash when `t` is empty and `full_output=True`.
- [tum-pbs/PhiFlow#219](https://github.com/tum-pbs/PhiFlow/pull/219)<br>
  Fixed an RK4 stage-4 bug in `fluid.incompressible_rk4` that dropped 4th-order temporal convergence to 3rd order.
- [solver-benchmark#691](https://github.com/open-energy-transition/solver-benchmark/pull/691)<br>
  Filtered legacy reference rows that leaked into solver variability checks.
- [ClickHouse/mcp-clickhouse#275](https://github.com/ClickHouse/mcp-clickhouse/pull/275)<br>
  Added FastMCP Keycloak OAuth environment loading with regression tests.
- [ggml-org/llama.cpp#33312](https://github.com/ggml-org/llama.cpp/pull/33312)<br>
  Added a warning when the GGUF converter dequantizes per-channel FP8 weights.

#### Interactive labs & writing

- [Tunnel-Taught WebGPU](https://zuhalsicimkaradavut.com/tunnel-taught/) · [Sparse Tomography Lab](https://huggingface.co/spaces/ZuhalSicim/sparse-tomography-lab) · [Float32 Microscope](https://zuhalsicimkaradavut.com/float32/) · [SQL 3VL Sandbox](https://zuhalsicimkaradavut.com/sql-null/) · [Five Judge Bugs](https://zuhalsicimkaradavut.com/five-judge-bugs/)
- [Tunnel-Taught official desk](https://huggingface.co/spaces/ZuhalSicim/tunnel-taught-desk) · [Scientia Finita WebGPU](https://scientia-finita.github.io) · [Cooling Surrogate](https://huggingface.co/spaces/ZuhalSicim/cooling-surrogate)
- Full write-ups and provenance links at [zuhalsicimkaradavut.com](https://zuhalsicimkaradavut.com)
- Writing on [DEV.to](https://dev.to/zuhalsicim) · [Medium](https://medium.com/@sicimzuhal) · [Bluesky](https://bsky.app/profile/zuhalsicimkaradavut.com)

</td>
</tr>
</table>

<details>
<summary><b>Open upstream PRs in review (25) &amp; full project index</b></summary>

#### Open upstream PRs
- [NVIDIA/warp#2485](https://github.com/NVIDIA/warp/pull/2485), [#2504](https://github.com/NVIDIA/warp/pull/2504) & [#2527](https://github.com/NVIDIA/warp/pull/2527): CUDA graph-capturable fixed-step iterative refinement in `KrylovSolve`, direct `u`-suffixed `wp::uint32` literal codegen, and CUDA APIC capture recording for `Mesh.refit()` / `Mesh.points` / `Mesh.velocities`
- [patrick-kidger/diffrax#811](https://github.com/patrick-kidger/diffrax/pull/811): snap `ClipStepSizeController` steps ending within a few ULP of `step_ts` or `prevbefore(jump_ts)` onto the target to prevent sliver steps
- [tum-pbs/PhiFlow#222](https://github.com/tum-pbs/PhiFlow/pull/222) & [#223](https://github.com/tum-pbs/PhiFlow/pull/223): physical grid spacing `field.dx` in `diffuse.fourier`, and fixing order-6 implicit finite differences (`laplace` and `spatial_gradient`)
- [tum-pbs/AeroTransformer#1](https://github.com/tum-pbs/AeroTransformer/pull/1): fix ADflow `min_totalRes` column index, `cal_loss` channel-axis slicing, and missing `folder` prefix in `surface_output=False` paths
- [proximafusion/raytrax#110](https://github.com/proximafusion/raytrax/pull/110): avoid power-series cancellation blowup in `jv_jax` and `jv_series_q` at large arguments
- [instadeepai/winnow#318](https://github.com/instadeepai/winnow/pull/318): verify precursor m/z agreement after joining mzTab PSMs to spectra so regenerated or reordered MGF files cannot silently corrupt scores
- [mistralai/mistral-common#529](https://github.com/mistralai/mistral-common/pull/529): preserve source soundfile encoding subtype on `Audio` and OpenAI audio converters so `PCM_24` WAVs are not silently truncated to `PCM_16`
- [tutao/oxmsg#11](https://github.com/tutao/oxmsg/pull/11): add `.createdOn()` and `.modifiedOn()` setters on `Email` and omit `PR_CLIENT_SUBMIT_TIME` on `MSGFLAG_UNSENT` drafts
- [SonarSource/sonar-scanner-cargo#83](https://github.com/SonarSource/sonar-scanner-cargo/pull/83): harden archive extraction against leaf-symlink overwrites and entry-order symlink escape chains (approved)
- [daisytuner/docc#1314](https://github.com/daisytuner/docc/pull/1314): pass DOCC compiler plugin options with `--pass-plugin-arg` on LLVM 24+
- [ggml-org/llama.cpp#33624](https://github.com/ggml-org/llama.cpp/pull/33624): circular `GGML_OP_PAD` `wrap_around` non-negative modulo index fix across CUDA, CPU, Vulkan, Metal and WebGPU
- [huggingface/transformers#51462](https://github.com/huggingface/transformers/pull/51462): bit-exact MXFP4 GGUF block dequantizer so `MXFP4_MOE` files load in Transformers
- [vllm-project/vllm#70680](https://github.com/vllm-project/vllm/pull/70680): compute fused-collective speedups against the fastest measured baseline
- [PrimeIntellect-ai/verifiers#3331](https://github.com/PrimeIntellect-ai/verifiers/pull/3331): validate `routed_experts` shape and router bounds atomically before mutating `trace.nodes`
- [supabase/mcp#676](https://github.com/supabase/mcp/pull/676): avoid double JSON-encoding `execute_sql` results in `mcp-server-supabase`
- [PrunaAI/pruna#805](https://github.com/PrunaAI/pruna/pull/805) & [#807](https://github.com/PrunaAI/pruna/pull/807): `set_to_eval` on `llama.cpp` models and diffusers generator drift across A/A passes
- [langfuse/langfuse-python#2175](https://github.com/langfuse/langfuse-python/pull/2175) & [#2176](https://github.com/langfuse/langfuse-python/pull/2176): child span exception handling and deterministic metric ordering in `ExperimentResult.format()`
- [restatedev/sdk-python#327](https://github.com/restatedev/sdk-python/pull/327), [prefix-dev/parselmouth#105](https://github.com/prefix-dev/parselmouth/pull/105), [unikraft/kraftkit#2993](https://github.com/unikraft/kraftkit/pull/2993)

#### More repositories
- **GPU & systems:** [spec-decode-under-load](https://github.com/zuhalsicim/spec-decode-under-load) (A100 vLLM speculative-decoding study, [write-up](https://huggingface.co/blog/ZuhalSicim/speculative-decoding-under-load-a100)), [int4-gemv-cuda](https://github.com/zuhalsicim/int4-gemv-cuda) (custom CUDA 4-bit GEMV kernel on Blackwell and T4), [gpu-fleet-scheduling](https://github.com/zuhalsicim/gpu-fleet-scheduling) (Alibaba GPU trace replay and speed calibration), [GPU Inference Lab](https://huggingface.co/spaces/ZuhalSicim/gpu-inference-lab)
- **Evaluation, retrieval & agents:** [sql-under-compression](https://github.com/zuhalsicim/sql-under-compression) ([DOI](https://doi.org/10.5281/zenodo.24711638), [explorer](https://huggingface.co/spaces/ZuhalSicim/sql-under-compression-explorer)), [release-gate](https://github.com/zuhalsicim/release-gate) (`zuhalsicim/release-gate@v1`, [app](https://huggingface.co/spaces/ZuhalSicim/release-gate)), [how-many-questions](https://github.com/zuhalsicim/how-many-questions) ([DOI](https://doi.org/10.5281/zenodo.24711636), [write-up](https://huggingface.co/blog/ZuhalSicim/4-bit-loss-200-questions-could-not-see)), [table-aware-chunking](https://github.com/zuhalsicim/table-aware-chunking), [resumable-eval](https://github.com/zuhalsicim/resumable-eval), [retrieval-model-choice](https://github.com/zuhalsicim/retrieval-model-choice), [masking-roundtrip](https://github.com/zuhalsicim/masking-roundtrip), [mailbox-env](https://github.com/zuhalsicim/mailbox-env)
- **Physics & quantum:** [quantum-vs-classical](https://github.com/zuhalsicim/quantum-vs-classical), [cancel-before-synthesis](https://github.com/zuhalsicim/cancel-before-synthesis), [battery-fade-explorer](https://github.com/zuhalsicim/battery-fade-explorer)

</details>

*Full-time software engineer building production Python, FastAPI, PostgreSQL, and Kubernetes services in Germany. [CV (EN)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_CV.pdf) · [Lebenslauf (DE)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_Lebenslauf.pdf)*
