Hi, I'm Zuhal, an ML engineer near Marburg, Germany.

At work I build LLM systems that customers use: agents that call tools over MCP, evals that run in CI on every change, and open models we serve ourselves with vLLM on our own GPUs.

On my own I take one question and measure it until the answer holds up:

- [sql-under-compression](https://github.com/zuhalsicim/sql-under-compression): does 4-bit hurt a code model? Yes. It costs 3.2 points on all 1,034 Spider questions (p < 0.001). A 200-question run didn't show it.
- [gpu-fleet-scheduling](https://github.com/zuhalsicim/gpu-fleet-scheduling): I replayed Alibaba's 6,742-GPU cluster trace. Sending each job to its fastest free GPU type cuts mean completion time by 53 %, and almost none of that comes from shorter queues.
- [cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate): a neural net that answers a cooling simulation 1,266 times faster than the solver. Its int8 copy passed every error threshold and still broke physics in 749 of 1,000 cases, so the release gate blocked it.
- [mixed-precision-stencils](https://github.com/zuhalsicim/mixed-precision-stencils): in a climate-style stencil, float32 silently drops 84.5 % of small updates. Storing the deviation from 288 K instead of the temperature fixes it.
- [tenant-guard](https://github.com/zuhalsicim/tenant-guard): I attacked my own multi-tenant API 252 times. With only the app filter, 108 got through. With Postgres row-level security underneath, none did.

Smaller ones: [table-aware-chunking](https://github.com/zuhalsicim/table-aware-chunking), [retrieval-model-choice](https://github.com/zuhalsicim/retrieval-model-choice), [masking-roundtrip](https://github.com/zuhalsicim/masking-roundtrip), [resumable-eval](https://github.com/zuhalsicim/resumable-eval), [release-gate](https://github.com/zuhalsicim/release-gate). My bachelor thesis on text-to-SQL: [Text-2-SQL](https://github.com/zuhalsicim/Text-2-SQL).

Before all this I co-designed, with a team in New York, an algorithm that finds the business processes hidden in 50,000 emails.

I wanted to be a physicist and still read physics and maths for fun. I also wrote a chess game with its own minimax bot ([ChessMania](https://github.com/zuhalsicim/ChessMania), [ChessBot](https://github.com/zuhalsicim/ChessBot)).

[LinkedIn](https://www.linkedin.com/in/zuhal-sicim-70908b167)
