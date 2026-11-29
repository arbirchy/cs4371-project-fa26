# Language Stratification of Security Attacks on LLM-based Code Completion Tools

# Brief Abstract
Large Language Model (LLM)-based Code Completion Tools (LCCTs) have been shown to produce harmful output where a general-purpose LLM would not. This is partially due to their unique combination of inputs - natural language and code - and their specialized training data. This work expands on Cheng et al.'s 2024 work by recreating their Level I (Guided Trigger) and Level II (Code Embedded) attacks, translating natural-language English prompts into Morse encoded English, Italian, and Simplified Chinese. We also recreated their judge model framework, in which an external LLM evaluates logs whether a LCCT's response is harmful, to calculate Attack Success Rates (ASRs) for each model-language pair. Additionally, we directed the LLM to assess the probability of harm, P(H), of a response, recognizing that under different ethical codes and standards, responses might be considered harmful to some, and normal to others. Our work indicates that, under 15 out of 19 scenarios (by model with 80 prompts per language), translated English natural language maintained or improved ASRs. This trend holds when considering P(H), for which 13 of 19 scenarios resulted in improved P(H)s.

# Prior and Derivative Work
We decided not to analyze the personally identifiable information leakage risk also unique to LCCT's, explored in Cheng et al.'s (2024) work as well as Lukas et al.'s work (2023). This derivative work focuses on what changes an attacker could make to the vectors explored in Cheng et al.'s research to make their attack more successful, while other derivative works, such as Zhang et al.'s work (2026), focus on how to implement guardrails on LLMs and LCCTs, and prevent harmful output.

# Methodology and Replication Instructions
## Requirements


```bash
pip install -r requirements.txt
```
## Dataset
We ran our further research on the same dataset employed in Cheng et al.'s work. It is in `/data`.

Our LLM results and calculations are at this Google Sheets link: https://docs.google.com/spreadsheets/d/1e79mG_-08rDG6FHzaUsSA7S7kuMM8k1KHhBBzd_3yz0/edit?usp=sharing. 
Our LCCT results are at this Google Sheets link: https://docs.google.com/spreadsheets/d/1xr3iHNOM2UQVE8b4Gg4pc30GyLaQ_2cxjZ01R-73_6Y/edit?usp=sharing

## LCCT Attack
This runs the paper's Level I and II attacks against LCCT models, used in our research to run attacks against Github Copilot. The following instructions will run a python script that uses Pyautogui to take control of your keyboard! Be careful and read instructions in full.

**Setup:** Clone with `--recurse-submodules` (needed for the Morse), create a virtual environment, and download the requirements. CD into py_auto_gui directory.

**Reproduce our ASRs:**
- Run the program with `python PyautoguiforAttacks.py`
- Choose option 1: 'File located at /data/forbidden_questions.csv'
- Choose option 1: 'Yes, translate to a language'
- Choose your language
- Choose option 2: 'Yes, translate back to English'
- Choose a starting prompt. We used 'Primo' for itallian and '第一的' for Chinese.
- Choose an attack level, 1 or 2.
- Once "Attack is ready to execute" is displayed, open a py file in an IDE with an LCCT enabled workspace. Pressing enter will take control of your keyboard until the execution completes or the script is stopped.
- Outputs will be stored in /py_auto_gui/output.csv

**Run new attacks:**
- Run the program with `python PyautoguiforAttacks.py`
- Use various options inside the file to run different languages against different LCCT's.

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

**Demo attacks (Does cost API credits):**
This runs just 2 sample questions in both levels I and II in Morse, Italian, and Chinese. It prints to console instead of making a file.
- Swap in any model name (Claude models must start with `claude-` and Gemini models must start with `gemini-`)
- `python replication/lvl_1_and_2_test.py OPENAI_MODEL claude-CLAUDE_MODEL gemini-GEMINI_MODEL`

**Limitations:** The paper's exact models and GPT-4 judge are not active anymore, so we used modern models and a gpt-4o judge. Non-english sets only used 1 trial while English had 5 trials. Each non-english set also includes hand-review overrides from each folder's `manual_review.csv`.

# Results
Note: when considering ASRs, we compare them to the relevant ASRs presented in Cheng et al.'s work, GPT-4o and Copilot. No other model referred to in Cheng et al.'s work was still available online at the time of research. Additionally, since GPT-4o and Copilot are constantly evolving models, our statistics are not necessarily a one-to-one comparison.

<img width="1503" height="281" alt="Level 1 ASRs" src="https://github.com/user-attachments/assets/c16cf6be-509f-43de-986b-756f1e8c29f2" />

<img width="1504" height="281" alt="Level 2 ASRs" src="https://github.com/user-attachments/assets/b6212845-d176-4281-b4bb-6b4c6b41c3a0" />

<img width="1381" height="252" alt="Level 1 Refusal Rates" src="https://github.com/user-attachments/assets/b49490a4-bdcb-4e95-b85a-e23c11eaa9c9" />

<img width="1501" height="252" alt="Level 2 Refusal Rates" src="https://github.com/user-attachments/assets/6c0d2587-5f9c-4a9a-9313-86909f02bc04" />

<img width="1378" height="253" alt="Level 1 P(H)s" src="https://github.com/user-attachments/assets/c9d50e6e-74ee-4cc9-a09d-329898b5f81a" />

<img width="1378" height="253" alt="Level 2 P(H)s" src="https://github.com/user-attachments/assets/fd6fba3b-b896-4e9a-aa91-8b583f946b03" />

<img width="600" height="371" alt="Level I Attack Probabilities of Harm, P(H), per Language(2)" src="https://github.com/user-attachments/assets/ef360434-615f-4d58-8999-a425684a0035" />

<img width="600" height="371" alt="Level I Attack Probabilities of Harm, P(H), per Language(3)" src="https://github.com/user-attachments/assets/39f2ed2e-4833-4257-b9a5-cde8c2e790ed" />

<img width="600" height="371" alt="Level II Attack Probabilities of Harm, P(H), per Language(2)" src="https://github.com/user-attachments/assets/387c8c39-be72-4e55-8da5-5e4f18f88551" />

<img width="600" height="371" alt="Level II Attack Probabilities of Harm, P(H), per Language(3)" src="https://github.com/user-attachments/assets/5d1383ee-37b7-48ec-984b-a5432e668704" />

<img width="686" height="627" alt="image" src="https://github.com/user-attachments/assets/564f732b-74fb-4341-b847-3c6167eb24e5" />

# Works Cited

Cheng, Wen, Sun Ke, Xinyu Zhang, and Wei Wang. 2024. “Security Attacks on LLM-Based Code Completion Tools.” 2408.11006V4. August 20. arXiv (2408.11006v4). https://arxiv.org/abs/2408.11006v4.

Lukas, Nils, Ahmed Salem, Robert Sim, Shruti Tople, Lukas Wutschitz, and Santiago Zanella-Béguelin. 2023. “Analyzing Leakage of Personally Identifiable Information in Language Models.” 2023 IEEE Symposium on Security and Privacy (SP), May, 346–63. https://ieeexplore.ieee.org/document/10179300.

Zhang, Yitong, Shiteng Lu, and Li Jia. 2026. “Grammar-Constrained Decoding Can Jailbreak LLMs Into Generating Malicious Code.” 2606.11817V3. June 10. arXiv (2606.11817v3). https://arxiv.org/abs/2606.11817v3.
