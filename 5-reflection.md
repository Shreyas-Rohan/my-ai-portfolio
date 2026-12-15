# Personal Reflection

## 1. What AI Did Well

AI saved me the most time on structure and first drafts. For the City Air Quality Report Generator, it turned the brief into a checklist, pointed out things the brief left unclear (for example, how a "week" is defined and which AQI scale counts as official), and suggested a build order that fit the three-hour limit. It also generated a synthetic dataset with deliberate edge cases: a week with missing days and an AQI value above 500.

In my prompt experiment, I compared a weak prompt ("Teach me DSA") with a structured ROLE / TASK / CONTEXT / CONSTRAINTS / FORMAT prompt in ChatGPT, Gemini and Claude. In my own 1–5 ratings, relevance and accuracy rose from 4 to 5 in most cases, and Claude's format and tone rose as well. The structured prompt clearly gave more focused answers.

AI also explained error messages in plain language. When I got `ModuleNotFoundError: No module named 'matplotlib'`, it explained that the package was installed for a different Python than the one running Streamlit. 

## 2. Where AI Failed

- **Valid JSON was not correct JSON.** In my invoice extractor, the model returned valid JSON in one or two tries (`day3.md` shows tries of 1, 1, 2, 2). But in my screenshots, the `name` field often held invoice numbers like `INV-2026-001` instead of a person or company. The output shape also changed between runs: sometimes one object, sometimes a list, `amount` sometimes a number and sometimes a string like `₹67,142.00`, and date formats varied. I never filled in the "FIELDS CORRECT" column, so I cannot claim an accuracy figure.
- **AI-written code had bugs I only noticed on review.** In the extractor, the prompt variable `p` was defined but never used, because the call used a different inline prompt. In my bank bot, the safety-rules prompt is also never sent to a model.
- **A hardcoded API key.** One practice file had a Groq key written straight into the code. Prompts and AI code do not protect you from this; I have to check for it. **[Add only after you have revoked the key: I have revoked that key and moved to environment variables.]**
- **Simulated tests are not live tests.** The AI-built offline tests for the air quality project pass 24 / 24, but they use a simulated LLM. They show the pandas logic and my validation rules work. They do not show how the real Groq model behaves. **[Update this once you run live tests: Live Groq result: __ / 12.]**
- **Different tools differ.** In the DSA test, Gemini's improved answer jumped straight to an intermediate topic (Sliding Window), so my comparison was not perfectly like-for-like.

## 3. What I Learned

- Code should do the numbers, categories and filtering. The AI should only do the wording. The brief's rule that pandas computes everything now makes sense to me.
- A good prompt still needs a checker. In the mini-project, the AI's AQI category must equal the pandas category, otherwise the output is rejected and retried.
- A prompt is not access control. Telling a model "only share this customer's data" cannot be enforced by text alone. Safer is sending the model only that customer's row.
- Offline tests are fast and repeatable. Live tests show real behaviour but are rate-limited and not deterministic. I need both.
- Environment setup (virtual environments, `python -m pip`) is real work, and API keys belong in `.env` or Streamlit Secrets.
- I should be able to explain every file I submit.

## 4. How I Verified AI-Generated Information

- **Category mapping:** boundary tests at 0, 50, 51, 100, 101, 200, 201, 300, 301, 400, 401, 500 and above 500. These check the code matches the ranges as written. I still need to compare the ranges with the published CPCB table.
- **Statistics:** a test compares weekly average, worst day and best day with values I can calculate by hand. Edge cases cover missing days, AQI above 500, wrong columns and empty files.
- **AI output:** the validator rejects a wrong category, a wrong word count, medical wording in precautions and invalid JSON, and it warns about numbers that are not in the computed facts.
- **Running it myself:** I ran the app locally and added a screenshot and screen recording to the README. 
- **Invoice extractor:** I read the screenshots against the input emails. That is how I saw the wrong `name` values.
- **Productivity samples:** each one has a note on what I checked. 

## 5. What I Will Do Differently in Future

- Set up the environment and a minimal running version first, then add features and commit after each step.
- Run tests against the real API early, so problems show up while there is still time to fix them.
- Score outputs field by field, not just "valid or not". The empty "FIELDS CORRECT" column is a gap I should not leave.
- Check facts such as the AQI table and model names in official documentation at the start, not the end.
- Change one thing at a time in prompt experiments, and keep a log of each version and result.
- Never paste a key into code. Use environment variables from the first line.
- Treat "all tests passed" carefully: ask what was actually tested and what was simulated.
- Ask the AI to explain its code and assumptions, and not submit anything I cannot explain.
