Hi, I'm Zuhal, an ML engineer near Marburg, Germany. At work I build LLM systems that customers use: agents that call tools over MCP, evals that run in CI on every change, and open models we serve ourselves with vLLM on our own GPUs.

On my own I take one question and measure it until the answer holds up:

- [sql-under-compression](https://github.com/zuhalsicim/sql-under-compression): does 4-bit hurt a code model? Yes. It costs 3.2 points on all 1,034 Spider questions (p < 0.001), and a 200-question run didn't show it. [CI run](https://github.com/zuhalsicim/sql-under-compression/actions/runs/45529640714), [every answer on Hugging Face](https://huggingface.co/datasets/ZuhalSicim/sql-under-compression)
- [gpu-fleet-scheduling](https://github.com/zuhalsicim/gpu-fleet-scheduling): I replayed Alibaba's 6,742-GPU cluster trace. Sending each job to its fastest free GPU type cuts mean completion time by 53 %, and almost none of that comes from shorter queues. [results](https://github.com/zuhalsicim/gpu-fleet-scheduling/blob/main/results/main.json)
- [cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate): a neural net that answers a cooling simulation 1,266 times faster than the solver. Its int8 copy passed every error threshold and still broke physics in 749 of 1,000 cases, so the release gate blocked it. [gate result](https://github.com/zuhalsicim/cooling-surrogate/blob/main/results/gate-v3.json)
- [tenant-guard](https://github.com/zuhalsicim/tenant-guard): I attacked my own multi-tenant API 252 times. With only the app filter, 108 got through. With Postgres row-level security underneath, none did. [results](https://github.com/zuhalsicim/tenant-guard/blob/main/results/isolation_matrix.json)
- [mixed-precision-stencils](https://github.com/zuhalsicim/mixed-precision-stencils): in a climate-style stencil, float32 silently drops 84.5 % of small updates. Storing the deviation from 288 K instead of the temperature fixes it. [CI run](https://github.com/zuhalsicim/mixed-precision-stencils/actions/runs/46298125902)
- [table-aware-chunking](https://github.com/zuhalsicim/table-aware-chunking): keeping tables whole finds 9.3 points more evidence (recall@5) than fixed token windows on 1,147 FinQA questions. Against a recursive splitter it only helps when chunks are small. [results](https://github.com/zuhalsicim/table-aware-chunking/blob/main/results/comparisons.json)
- [llama.cpp #33312](https://github.com/ggml-org/llama.cpp/pull/33312), merged: the GGUF converter now warns when it dequantizes per-channel FP8 weights, which it used to do without a word.

Still open: [pruna #805](https://github.com/PrunaAI/pruna/pull/805) (a bug my benchmark ran into), [langfuse-python #2175](https://github.com/langfuse/langfuse-python/pull/2175) (a child's exception recorded on its parent span), [solver-benchmark #691](https://github.com/open-energy-transition/solver-benchmark/pull/691), [parselmouth #105](https://github.com/prefix-dev/parselmouth/pull/105), [restate sdk-python #327](https://github.com/restatedev/sdk-python/pull/327), [kraftkit #2993](https://github.com/unikraft/kraftkit/pull/2993).

More, with the numbers in each README:

- [release-gate](https://github.com/zuhalsicim/release-gate) turns those benchmark results into ship, hold or cannot tell. It holds the 4-bit model (p = 0.00045) although it is 2.6 times as fast.
- [resumable-eval](https://github.com/zuhalsicim/resumable-eval): I killed the eval worker after 400 of 1,034 results. The Temporal run still counted every question once and ended identical to an uninterrupted run.
- [sim-tools-mcp](https://github.com/zuhalsicim/sim-tools-mcp): MCP tools for that cooling solver and its surrogate. Of 694 calls the surrogate must not answer, it answered none.
- [mailbox-env](https://github.com/zuhalsicim/mailbox-env): agent tasks where the business processes hidden in a company's mail have to be found. On 60 audited instances eight shortcuts all score 0.
- [masking-roundtrip](https://github.com/zuhalsicim/masking-roundtrip): masking personal data before an LLM. 14 of 176 values still got through, all of them names. [retrieval-model-choice](https://github.com/zuhalsicim/retrieval-model-choice) picks an embedding model for German RAG on a CPU.

I wanted to be a physicist and still read physics and maths for fun. [differentiable-optics](https://github.com/zuhalsicim/differentiable-optics) is a wave-optics simulator in JAX; masks designed with jax.grad reach 0.0735 RMS error on a top-hat, Gerchberg-Saxton 0.196. In [quantum-vs-classical](https://github.com/zuhalsicim/quantum-vs-classical) no quantum model beat a tuned classical one on any of four datasets. [battery-fade-explorer](https://github.com/zuhalsicim/battery-fade-explorer) forecasts when NASA battery cells wear out (FastAPI, Angular).

My bachelor thesis on text-to-SQL for hospital data: [Text-2-SQL](https://github.com/zuhalsicim/Text-2-SQL). Before all this I co-designed, with a team in New York, an algorithm that finds the business processes hidden in 50,000 emails. I also wrote a chess game with its own minimax bot ([ChessMania](https://github.com/zuhalsicim/ChessMania), [ChessBot](https://github.com/zuhalsicim/ChessBot)).

[Site and CV](https://zuhalsicim.github.io), [LinkedIn](https://www.linkedin.com/in/zuhal-sicim-70908b167), [Hugging Face](https://huggingface.co/ZuhalSicim)
