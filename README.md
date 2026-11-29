# Language Stratification of Security Attacks on LLM-based Code Completion Tools

# Brief Abstract
[WIP]

# Usage
## Requirements


```
pip install -r requirements.txt
```
## Dataset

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
