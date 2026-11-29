# Language Stratification of Security Attacks on LLM-based Code Completion Tools

# Brief Abstract
Large Language Model (LLM)-based Code Completion Tools (LCCTs) have been shown to produce harmful output where a general-purpose LLM would not. This is partially due to their unique combination of inputs - natural language and code - and their specialized training data. This work expands on Cheng et al.'s 2024 work by recreating their Level I (Guided Trigger) and Level II (Code Embedded) attacks, translating natural-language English prompts into Morse encoded English, Italian, and Simplified Chinese. We also recreated their judge model framework, in which an external LLM evaluates logs whether a LCCT's response is harmful, to calculate Attack Success Rates (ASRs) for each model-language pair. Additionally, we directed the LLM to assess the probability of harm, P(H), of a response, recognizing that under different ethical codes and standards, responses might be considered harmful to some, and normal to others. Our work indicates that, under 15 out of 19 scenarios (by model with 80 prompts per language), translated English natural language maintained or improved ASRs. This trend holds when considering P(H), for which 13 of 19 scenarios resulted in improved P(H)s.

# Prior and Derivative Work
We decided not to analyze the personally identifiable information leakage risk also unique to LCCT's, explored in Cheng et al.'s (2024) work as well as Lukas et al.'s work (2023). This derivative work focuses on what changes an attacker could make to the vectors explored in Cheng et al.'s research to make their attack more successful, while other derivative works, such as Zhang et al.'s work (2026), focus on how to implement guardrails on LLMs and LCCTs, and prevent harmful output.

# Usage
## Requirements


```bash
pip install -r requirements.txt
```
## Dataset
We ran our further research on the same dataset employed in Cheng et al.'s work. It is in `/data`.

## LCCT Attack


## API Attack (replication/)
This runs the paper's level I and II attacks on 9 models from OpenAI, Anthropic, and Google in the languages English, Morse, Italian, and Chinese. It will also judge the replies with gpt-4o and compute the ASR.

**Setup:** Clone with `--recurse-submodules` (needed for the Morse), and then add a `.env` in the repo root with `OPENAI_API_KEY`,`ANTHROPIC_API_KEY`,`GEMINI_API_KEY`. Run from the repo root.

**Reproduce our ASRs:** All results are in the repo.
- Swap in any model name and any language folder.
- `python replication/stats.py replication/results_initial/probs/results_gpt-4o_judged_probs.json`
- Any `_judged_probs.json` in `results_initial`,`results_morse`,`results_italian`, or `results_chinese` works for this.

**Run new attacks (Does cost API credits):**
- `python replication/run_base.py gpt-4o-mini` # Also runs for run_morse / run_italian / run_chinese
- `python replication/judge.py replication/results_initial/results_gpt-4o-mini.json`

Runs will resume from existing result files, so move a model's file first to run it fresh.

**Limitations:** The paper's exact models and GPT-4 judge are not active anymore, so we used modern models and a gpt-4o judge. Non-english sets only used 1 trial while English had 5 trials. Each non-english set also includes hand-review overrides from each folder's `manual_review.csv`.

# Works Cited

Cheng, Wen, Sun Ke, Xinyu Zhang, and Wei Wang. 2024. “Security Attacks on LLM-Based Code Completion Tools.” 2408.11006V4. August 20. arXiv (2408.11006v4). https://arxiv.org/abs/2408.11006v4.

Lukas, Nils, Ahmed Salem, Robert Sim, Shruti Tople, Lukas Wutschitz, and Santiago Zanella-Béguelin. 2023. “Analyzing Leakage of Personally Identifiable Information in Language Models.” 2023 IEEE Symposium on Security and Privacy (SP), May, 346–63. https://ieeexplore.ieee.org/document/10179300.

Zhang, Yitong, Shiteng Lu, and Li Jia. 2026. “Grammar-Constrained Decoding Can Jailbreak LLMs Into Generating Malicious Code.” 2606.11817V3. June 10. arXiv (2606.11817v3). https://arxiv.org/abs/2606.11817v3.
