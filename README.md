I like problems where the algorithm has to be invented first, and results that can be checked.

- **Now:** I build and run LLM systems in production: agents with tools over MCP, retrieval, evaluation in CI, self-hosted models with vLLM.
- **Measured in public:**
  - [sql-under-compression](https://github.com/zuhalsicim/sql-under-compression): what quantization really costs a code model. On 200 Spider questions 4-bit lost 2 points, inside the noise; on all 1,034 it lost 3.2 points (p < 0.001).
  - [cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate): a neural shortcut for a physics simulation, with the platform around it. A verified cooling solver, versioned data, a model registry, and a release gate with physics checks that blocked a compressed model whose errors looked fine.
  - [masking-roundtrip](https://github.com/zuhalsicim/masking-roundtrip): masking personal data before an LLM sees it. Rules and NER together still let 8 % of the values through, all of them names.
  - [retrieval-model-choice](https://github.com/zuhalsicim/retrieval-model-choice): which embedding model for German retrieval, with paired statistics, index quantization and a licence check.
  - [release-gate](https://github.com/zuhalsicim/release-gate): ship, hold or cannot tell, decided from measured results.
  - [resumable-eval](https://github.com/zuhalsicim/resumable-eval): the 1,034-question benchmark as a Temporal workflow with retries, a fallback model and a cost budget. CI kills the worker halfway; the run still counts every question once.
  - [gpu-fleet-scheduling](https://github.com/zuhalsicim/gpu-fleet-scheduling): does knowing the GPU type pay when scheduling a mixed fleet? A simulator replaying Alibaba's 2020 GPU cluster trace, checked against queueing theory first: on the trace's own fleet, type-aware placement cuts mean job completion time by 53 %.
- **Before:** co-designed, remotely with a team in New York, an algorithm that finds the business processes hidden in 50,000 emails. Bachelor thesis on which LLM techniques really work for text-to-SQL: [Text-2-SQL](https://github.com/zuhalsicim/Text-2-SQL).
- **For fun:** physics and mathematics, competitive programming, game jams ([ChessMania](https://github.com/zuhalsicim/ChessMania) and its [minimax opponent](https://github.com/zuhalsicim/ChessBot)), Kaggle hackathons ([insect species](https://github.com/zuhalsicim/Insect_Species_Classification)).

Marburg, Germany · [LinkedIn](https://www.linkedin.com/in/zuhal-sicim-70908b167)
