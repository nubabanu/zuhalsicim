I'm Zuhal Karadavut (born Sicim, hence the username), an ML engineer near Marburg, Germany. I build LLM systems at work, and in my own time I take one question and measure it until the answer holds up.

Every result below, each number linked to its proof, is on one page: [zuhalsicimkaradavut.com](https://zuhalsicimkaradavut.com). Open to remote work or to moving within Germany.

- Merged into llama.cpp: [#33312](https://github.com/ggml-org/llama.cpp/pull/33312). The GGUF converter used to dequantize per-channel FP8 weights without a word. Now it warns.
- Merged into SciPy: [#26906](https://github.com/scipy/scipy/pull/26906). `odeint` with `full_output=True` crashed on an empty `t`, because it sized its step arrays as `len(t) - 1`. Reported in 2020, fixed with one line and a regression test.
- 4-bit costs Qwen2.5-Coder-1.5B 3.2 points on all 1,034 Spider questions (59 lost, 26 gained, p < 0.001). My first run with 200 questions could not see it. [sql-under-compression](https://github.com/zuhalsicim/sql-under-compression), [CI run](https://github.com/zuhalsicim/sql-under-compression/actions/runs/45529640714), [every answer](https://huggingface.co/datasets/ZuhalSicim/sql-under-compression)
- On a replay of Alibaba's 6,742-GPU trace, sending each job to its fastest free GPU type cuts mean completion time by 53 % at benchmark GPU speeds. Then I checked those speeds against the trace's own repeated jobs: an old GPU took 1.01 times as long as a P100, not the 3.1 the benchmarks predict, and the gain falls to a few percent. [gpu-fleet-scheduling](https://github.com/zuhalsicim/gpu-fleet-scheduling), [results](https://github.com/zuhalsicim/gpu-fleet-scheduling/blob/main/results/main.json), [calibration](https://github.com/zuhalsicim/gpu-fleet-scheduling#calibration-does-the-trace-show-the-assumed-speeds)
- My cooling surrogate answers 1,266 times faster than the solver it learned from. Its int8 copy passed every error threshold and still broke physics in 749 of 1,000 cases, so the release gate blocked it. [cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate), [gate result](https://github.com/zuhalsicim/cooling-surrogate/blob/main/results/gate-v3.json)
- I attacked my own multi-tenant API 252 times. With only the app filter, 108 got through. With Postgres row-level security underneath, none did. [tenant-guard](https://github.com/zuhalsicim/tenant-guard), [results](https://github.com/zuhalsicim/tenant-guard/blob/main/results/isolation_matrix.json)
- In a climate-style stencil, float32 silently drops 84.5 % of small updates. Storing the deviation from 288 K fixes it. [mixed-precision-stencils](https://github.com/zuhalsicim/mixed-precision-stencils), [CI run](https://github.com/zuhalsicim/mixed-precision-stencils/actions/runs/46298125902)

Try it in the browser: [release-gate](https://huggingface.co/spaces/ZuhalSicim/release-gate), [all 1,034 answers](https://huggingface.co/spaces/ZuhalSicim/sql-under-compression-explorer), [cooling-surrogate](https://huggingface.co/spaces/ZuhalSicim/cooling-surrogate), [gpu-fleet-scheduling](https://huggingface.co/spaces/ZuhalSicim/gpu-fleet-scheduling). The 4-bit story is written up on [Hugging Face](https://huggingface.co/blog/ZuhalSicim/4-bit-loss-200-questions-could-not-see).

Pull requests to other projects:

- [llama.cpp #33312](https://github.com/ggml-org/llama.cpp/pull/33312), merged: the FP8 warning above
- [SciPy #26906](https://github.com/scipy/scipy/pull/26906), merged: the empty `t` fix above
- [vLLM #70680](https://github.com/vllm-project/vllm/pull/70680), open: fused-collective speedups measured against the fastest baseline, not only the compiled one
- [transformers #51462](https://github.com/huggingface/transformers/pull/51462), open: reads MXFP4 blocks, so MXFP4_MOE GGUF files load
- [pruna #805](https://github.com/PrunaAI/pruna/pull/805), open: a bug my benchmark ran into, `set_to_eval` called `Llama.eval()`, which runs the model instead of switching a mode
- [solver-benchmark #691](https://github.com/open-energy-transition/solver-benchmark/pull/691), merged: reference rows of old-format CSVs leaked into the results
- [langfuse-python #2175](https://github.com/langfuse/langfuse-python/pull/2175), open: a child's exception was recorded on its parent span
- [restate sdk-python #327](https://github.com/restatedev/sdk-python/pull/327), open: dependency licence checks in CI
- [parselmouth #105](https://github.com/prefix-dev/parselmouth/pull/105) and [kraftkit #2993](https://github.com/unikraft/kraftkit/pull/2993), open: site-packages paths of free-threaded and Python 3.15 builds, and float64 Kconfig values printed as plain numbers

More, with the numbers in each README: [release-gate](https://github.com/zuhalsicim/release-gate) turns benchmark results into ship, hold or cannot tell, and holds the 4-bit model although it is 2.6 times as fast. [resumable-eval](https://github.com/zuhalsicim/resumable-eval) survives a killed worker and still counts every question once. [table-aware-chunking](https://github.com/zuhalsicim/table-aware-chunking), [masking-roundtrip](https://github.com/zuhalsicim/masking-roundtrip), [retrieval-model-choice](https://github.com/zuhalsicim/retrieval-model-choice), [sim-tools-mcp](https://github.com/zuhalsicim/sim-tools-mcp) and [mailbox-env](https://github.com/zuhalsicim/mailbox-env) are smaller questions about RAG, privacy and agents.

I wanted to be a physicist and still read physics and maths for fun. [differentiable-optics](https://github.com/zuhalsicim/differentiable-optics) is a wave-optics simulator in JAX; masks designed with jax.grad reach 0.0735 RMS error on a top-hat, Gerchberg-Saxton 0.196. In [quantum-vs-classical](https://github.com/zuhalsicim/quantum-vs-classical) no quantum model beat a tuned classical one on any of four datasets. [battery-fade-explorer](https://github.com/zuhalsicim/battery-fade-explorer) forecasts when NASA battery cells wear out.

My bachelor thesis on text-to-SQL for hospital data: [Text-2-SQL](https://github.com/zuhalsicim/Text-2-SQL). Before all this I co-designed, with a team in New York, an algorithm that finds the business processes hidden in 50,000 emails. I also wrote a chess game with its own minimax bot ([ChessMania](https://github.com/zuhalsicim/ChessMania), [ChessBot](https://github.com/zuhalsicim/ChessBot)).

[Site and CV](https://zuhalsicimkaradavut.com), [LinkedIn](https://www.linkedin.com/in/zuhal-sicim-70908b167), [XING](https://www.xing.com/profile/Zuhal_Karadavut), [Hugging Face](https://huggingface.co/ZuhalSicim), [DEV](https://dev.to/zuhalsicim)
