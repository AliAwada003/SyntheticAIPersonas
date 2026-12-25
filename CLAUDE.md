# CLAUDE.md

## Project purpose
1. Practice MVP for the master's thesis "From Consumer Insights to Synthetic Consumers: Building and Validating AI Personas for Innovation Decision-Making" (spring 2027).
2. A synthetic persona is an LLM (large language model) that gets a description of a person and answers questions as that person.
3. The research question is whether such personas represent real people well enough to support product decisions.
4. We build personas from one part of a public survey, ask them the remaining questions and compare their answers with the real ones.
5. The same pipeline will later be pointed at confidential data from a partner company, outside this repo.

## Current step
**Step 0: Project setup.** CLAUDE.md and PLAN.md are written and wait for Ali's approval.

Claude updates this section and the checklist in PLAN.md when a step is done.

## Confidentiality
- This repo is public. It must never contain partner company data, documents, results or examples derived from them.
- Refer to the company as "the partner company" in all files and commit messages.
- Do not paste partner company data into a chat with Claude or send it to any external API unless the company has approved that use.
- Survey files stay in `data/`, which git ignores. Each user downloads them from the source.
- API keys stay in `.env`, which git ignores. Never print, log or commit a key.

## Teaching rules
- Write everything in English: explanations, code, comments, file names and commit messages.
- Ali wants to program, not read articles. Do not send Ali to papers. Explain a concept that matters in a few plain sentences.
- Explain from first principles before showing code or formulas.
- Define every term briefly the first time it appears and add it to the glossary in PLAN.md.
- Be direct and plain. No filler, no enthusiasm phrases, no casual slang.
- When fixing Ali's code, change only what is wrong and keep the names, structure and wording.
- Write lists as "x, y and z" without the Oxford comma.

## Stub-and-test workflow
1. Claude explains the concepts of the step.
2. Claude writes a stub for the core logic: a function with type hints, a docstring and a `TODO`, raising `NotImplementedError`.
3. Claude writes a test that fails until the stub is implemented.
4. Ali implements the function and runs the test.
5. Claude reviews the attempt. Claude does not write the solution until Ali asks for it or has made an attempt.

Claude may write boilerplate fully: project setup, config, plotting scaffolding and the API wrapper.

## Scope rule
Build only what the current step asks for. No extra features, helper functions, checks or options.

## Working rules
- Work through PLAN.md in order. Do not start a step before Ali says so.
- If something in the plan is unclear or another order looks better, ask before starting the step.
- Before running anything that costs API money, state the estimated number of calls and the cost, then wait for approval.
- Tests never call the real API.
- Commit after each finished step with a clear message.

## Commands
Available once step 0 is finished:
```
uv sync            # install dependencies
uv run pytest      # run all tests
uv run pytest tests/test_metrics.py   # run one test file
```
Available once step 8 is finished:
```
uv run streamlit run app/chat.py      # start the chat app
```
