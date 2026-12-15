# My AI Portfolio

**Name:** Shreyas Rohan S
**Course / Batch:** B.E CSE
**GitHub username:** https://github.com/Shreyas-Rohan
**Programme:** T.I.M.E. Generative AI Module (individual portfolio)

## About this portfolio
This repository holds my own work from the Generative AI module: prompt experiments, AI-assisted coding, productivity samples, my individual mini-project and a reflection. Where something is unfinished or an AI output was wrong, I have said so.

## Skills learned
- Writing structured prompts (role, task, context, constraints, format) and comparing the same prompt across ChatGPT, Gemini and Claude
- Using AI to write Python and Streamlit code, then reading, running and debugging it myself
- Calling the Groq API from Python and asking for JSON output
- Validating AI output with code (JSON checks, retries, rule checks) instead of trusting it
- Using pandas for all calculations and keeping the LLM for wording only
- Keeping API keys out of code (`.env`, Streamlit Secrets)
- Writing offline tests with a simulated LLM
- Spotting hallucinations, wrong fields and privacy risks

## Contents
| Folder / file | What is inside |
|---|---|
| [1-prompt-templates](1-prompt-templates/) | Prompts with weak and improved versions and scores |
| [2-ai-coding](2-ai-coding/) | AI-written code, one bug I found, the fix and how I found it |
| [3-productivity](3-productivity/) | An AI-made summary, email and slide outline, each with a verification note |
| [4-ai-mini-project](4-ai-mini-project/) | City Air Quality Report Generator |
| [5-reflection.md](5-reflection.md) | What AI did well, where it failed, what I learned, what I will do differently |

## Mini-project in one line
**City Air Quality Report Generator:** turns daily air-quality readings into a weekly public report. pandas computes every number and AQI category, a Groq-hosted LLM only writes the wording, and any AI text whose category differs from pandas is rejected.

- **Stack:** Python, Streamlit, pandas, matplotlib, Groq API
- **Model:** `llama-3.3-70b-versatile`
- **Live app:** ______________________ (add after deploying)

## Honest status
- Offline tests: 24 / 24 pass (real pandas logic, simulated LLM).
- Live Groq tests and the one-prompt-change re-test: ______ (fill in when done).
- Only the prompts listed in `1-prompt-templates/` have recorded scores.

## Running the mini-project
```bash
cd 4-ai-mini-project
pip install -r requirements.txt
cp .env.example .env     # add your own GROQ_API_KEY
python -m streamlit run app.py
```
No API keys are stored in this repository.
