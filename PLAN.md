# PLAN.md

In this file "I" means Ali and "you" means Claude.

## Core idea
A synthetic persona is only useful if the distribution of its answers matches the distribution of real answers. The pipeline is:

1. Take a public survey with real respondents.
2. Build one persona per respondent from some of their answers (the visible part).
3. Ask the LLM the remaining questions (the hidden part).
4. Compare the synthetic answers with the real answers using several metrics.
5. Repeat with different persona designs and baselines to see what helps.

## Changes to the original plan
| Step | Change | Why |
|---|---|---|
| 3 | Temperature is explained but not used as a setting. | Current Claude models reject any non-default temperature. |
| 3 | The cache key includes a run number. | Otherwise a rerun returns the cached answer and stability in step 5 always looks perfect. |
| 4 | "Demographics only" is not built again. | It is already variant A from step 2. Step 4 adds the random and no-persona baselines. Variant A is the third. |
| 1, 5 | Hidden questions must have ordered answers. | Wasserstein distance and spread need an order between the answers. |
| 6 | The 20 respondents used while adjusting prompts are left out. | Testing on the people used for tuning makes results look better than they are. |

## Planned folder structure
```
data/              survey files (ignored by git)
cache/             saved LLM responses (ignored by git)
results/           tables and plots
src/personas/      pipeline code
tests/             tests
app/               chat app (step 8)
```

---

## Step 0: Project setup

**Purpose.** Experiments in the thesis must be repeatable. Fixed dependency versions, a test command and safe key handling make that possible.

**Concepts**
- *Virtual environment*: a private set of Python packages for one project, so projects do not break each other.
- *uv*: a tool that creates the virtual environment and records exact package versions in a lock file.
- *API key*: a secret string that identifies your account and is billed for its use.
- *.env file*: a local text file with secrets, read when the program starts and never committed.
- *Unit test*: a small program that checks one function against a known answer.

**What I implement.** Nothing. This step is boilerplate. You create an API key and put it in `.env`.

**What you provide.** `pyproject.toml`, the folder structure, `.gitignore`, `.env.example`, a small Anthropic client module and one passing test that does not call the API.

**How to verify.** `uv sync` and `uv run pytest` succeed. `git check-ignore .env data cache` prints all three names.

**Done when**
- [ ] CLAUDE.md and PLAN.md approved
- [ ] Dependencies install with one command
- [ ] The test passes
- [ ] `.env`, `data/` and `cache/` are ignored by git
- [ ] First commit

---

## Step 1: Data

**Purpose.** To judge synthetic answers we need real answers from the same people. The survey plays the role that consumer insight data will play in the thesis.

**Concepts**
- *Respondent*: one person who answered the survey. Usually one row in the table.
- *Variable*: one question or property. Usually one column.
- *Categorical variable*: its values are names without order, such as region.
- *Ordinal variable*: its values have an order, but the distance between them is not necessarily equal, such as education level.
- *Likert scale*: an ordered answer scale for agreement, for example 1 = strongly agree to 5 = strongly disagree.
- *Missing value*: no usable answer. "Refused", "don't know" and "was never asked" mean different things and should be counted separately before rows are dropped.
- *Split ballot*: the survey gives different question sets to different random groups. Many missing values then mean "never asked". Our hidden questions must have been asked to the same people.
- *Survey weight*: a number saying how many people in the population a respondent stands for. We compare each persona with its own respondent, so we do not need weights. We would need them to make claims about a whole population.

**Survey choice.** Recommended: General Social Survey (GSS), year 2022.

| Survey | Access | For | Against |
|---|---|---|---|
| GSS (USA) | Direct download, no registration needed | Many attitude questions. The 2022 file has a real ranking question that step 7 can use. | American respondents |
| World Values Survey | Non-profit use, citation required, no redistribution of files | Many countries | Fewer details per person for our purpose |
| European Social Survey | Terms to be checked before use | Includes Sweden, closer to the partner company's market | No ranking question identified yet |

The GSS site asks for responsible use of the data. It does not state clearly whether the files may be redistributed, so we do not commit them.

**What I implement.** `load_survey` in `src/personas/data.py`: read the file, keep the chosen columns, turn missing codes into missing values and drop incomplete rows. I also choose the variables from a shortlist: 5 to 10 hidden attitude questions with ordered answers and 5 to 10 persona inputs.

**What you provide.** Download instructions, the variable shortlist with exact question wording, an exploration script, the stub and a test on a small invented table.

**How to verify.** The test passes. The value counts for two chosen variables match the published codebook (the document listing every variable and its answer counts).

**Done when**
- [ ] Survey chosen, terms and citation noted
- [ ] File downloaded to `data/`
- [ ] Hidden questions and persona inputs chosen
- [ ] No hidden question is nearly the same as an input
- [ ] Number of usable respondents known
- [ ] `load_survey` test passes
- [ ] Commit

---

## Step 2: Persona builder

**Purpose.** The thesis needs a persona generation method. This step turns "which information should a persona contain?" into something we can test.

**Concepts**
- *Prompt*: the text sent to the LLM.
- *Demographics*: background facts such as age, gender, education and region.
- *Persona variant*: one design for the description. Variant A has demographics only. Variant B has demographics plus earlier answers.
- *Leakage*: the persona text contains the answer we want to predict, directly or through a nearly identical question. Results then look good for the wrong reason.

**What I implement.** `build_persona(row, variant)` in `src/personas/persona.py`: one respondent row in, one text description out.

**What you provide.** A table that maps survey codes to readable text, the stub and tests for both variants, including one that fails if a hidden question appears in the text.

**How to verify.** The tests pass. I read five personas next to their rows and find no wrong or missing facts.

**Done when**
- [ ] Variant A works
- [ ] Variant B works
- [ ] Leakage test passes
- [ ] Five personas checked by hand
- [ ] Commit

---

## Step 3: LLM runner

**Purpose.** This is the measuring instrument of the thesis. It must return answers on the original scale, and every answer must be traceable to the exact prompt that produced it.

**Concepts**
- *Token*: the unit an LLM reads and writes, often a word or part of a word. Price is per token, with separate rates for input and output.
- *Temperature*: a number controlling how random the choice of the next token is. Low values favour the most likely token, high values spread the choice. Current Claude models only accept the default value, so we do not tune it. Answers can therefore vary between runs, and step 5 measures how much.
- *Structured output*: the API is told to return data in a fixed format, here one of the allowed answer codes, instead of free text.
- *Parsing*: turning the response into a value the program can use.
- *Cache*: saved results. The key is built from model, prompt, settings and run number. The same key returns the saved answer without a new call.
- *Thinking tokens*: text some models produce internally before answering. They are billed as output.

**What I implement.** `cache_key` and `ask_persona` in `src/personas/runner.py`: look in the cache, call the wrapper if needed, save the response and return the parsed answer. Each question is a separate call, so one answer cannot influence the next.

**What you provide.** The API wrapper with structured output, a fake client so tests cost nothing, the stubs, the tests and a script for the 20-respondent trial.

**Cost estimate.** Assumes 8 hidden questions, 500 input tokens and 200 output tokens per call. The token counts are guesses that the trial replaces with measurements. Prices were checked on 2026-12-25.

| Model | Input / output per million tokens | Trial: 20 x 8 = 160 calls |
|---|---|---|
| Claude Haiku 5.5 | $0.10 / $0.50 | about $0.02 |
| Claude Sonnet 5.6 | $2 / $10 | about $0.50 |
| Claude Opus 5.6 | $4 / $20 | about $1 |

I choose the model before the trial. Suggestion: Haiku 5.5 while building, then decide in step 6 whether a larger model is worth testing.

**How to verify.** The tests pass. Running the trial a second time makes zero API calls. Every answer is on the original scale.

**Done when**
- [ ] Model chosen and trial cost approved
- [ ] Tests pass without calling the API
- [ ] Trial with 20 respondents finished
- [ ] Second run makes zero calls
- [ ] Real tokens and cost per call noted here
- [ ] Commit

---

## Step 4: Baselines

**Purpose.** A score means nothing alone. If personas reach 45% accuracy and random guessing reaches 20%, the personas know something. If the LLM without a persona also reaches 45%, the persona adds nothing.

**Concepts**
- *Baseline*: a simple method that a more advanced method must beat to be worth using.
- *Random baseline*: picks each allowed answer with equal probability. Shows the score of knowing nothing.
- *No-persona baseline*: the LLM gets only the question. Shows what the model assumes about people in general.
- *Demographics-only baseline*: variant A from step 2. Shows whether the earlier answers in variant B add anything.

**What I implement.** `random_baseline` and `no_persona_prompt` in `src/personas/baselines.py`.

**What you provide.** Stubs, tests and a script that runs the baselines on the same 20 respondents.

**Cost estimate.** At most 320 new calls: 160 without persona and 160 for variant A if it was not used in the trial. About $0.05 with Haiku 5.5.

**How to verify.** The tests pass. The random answers are spread about evenly over the scale and are identical when the same random seed (the start value of the random generator) is used.

**Question to settle before this step.** Should we add a baseline that draws answers from the real overall distribution? It matches the distribution almost perfectly while knowing nothing about any individual, so it shows why one metric is not enough. It needs no API calls. It is not in the original plan, so I decide.

**Done when**
- [ ] Extra baseline decided
- [ ] Random baseline works
- [ ] No-persona baseline works
- [ ] All baselines run on the 20 respondents
- [ ] Commit

---

## Step 5: Metrics

**Purpose.** This is the core of the validation framework. Each metric catches a failure that the others miss.

**Concepts**
- *Accuracy*: the share of answers that match exactly.
- *Mean absolute error*: the average number of scale steps between the synthetic and the real answer. Unlike accuracy, it separates a near miss from a large one.
- *Distribution*: how often each answer occurs in a group.
- *Wasserstein distance*: picture each distribution as a pile of sand on the scale. The distance is the least work needed to reshape one pile into the other, as amount moved times steps moved. Zero means identical. It treats the steps on the scale as equally long, which is an assumption for Likert answers.
- *Variance and standard deviation*: measures of how far answers spread around their mean. The standard deviation is the square root of the variance.
- *Distribution collapse*: synthetic answers gather on a few typical values, so the group looks more alike than real people are. The mean can still be correct.
- *Spread ratio*: synthetic standard deviation divided by real standard deviation. Below 1 points to collapse.
- *Stability*: how often the same persona gives the same answer when asked again.
- *Prompt sensitivity*: how much answers change when the wording changes but the meaning does not.

**What I implement.** In `src/personas/metrics.py`: `accuracy`, `mean_absolute_error`, `wasserstein`, `spread_ratio`, `stability` and `prompt_sensitivity`.

**What you provide.** Stubs and small test cases with answers that can be checked by hand, such as identical groups, a group shifted by one step and a fully collapsed group.

**How to verify.** The tests pass. I can explain a case where accuracy is good and spread is bad, and a case where the distribution matches but accuracy is poor.

**Done when**
- [ ] All six metric tests pass
- [ ] Metrics run on the 20-respondent results
- [ ] Both cases explained in my own words
- [ ] Commit

---

## Step 6: Experiment and plots

**Purpose.** This is the first real answer to the thesis question: which persona design helps, by how much and where it fails.

**Concepts**
- *Sample size*: the number of respondents. With few of them, differences between variants may be chance.
- *Bootstrap*: draw respondents again at random with replacement many times and recompute the metric each time.
- *Confidence interval*: the range that contains the middle 95% of the bootstrap results. It shows how uncertain a number is.
- *Memorisation risk*: the LLM may have seen published results of the survey during training. A good match could then be recall instead of simulation. We cannot rule this out with public data, so it must be stated as a limitation.

**What I implement.** `run_experiment` in `src/personas/experiment.py`, which loops over variants, respondents and questions, and `bootstrap_interval` in `src/personas/metrics.py`. I write the interpretation.

**What you provide.** Stubs, tests, plotting scaffolding, the results table layout and questions that challenge my interpretation.

**Cost estimate.** 300 respondents x 8 questions x 3 LLM variants = 7,200 calls. Stability (50 respondents, 4 extra runs) adds 1,600 calls and prompt sensitivity (50 respondents, 2 extra wordings) adds 800, each for one variant. The total is 9,600 calls: about $1.50 with Haiku 5.5, $29 with Sonnet 5.6 or $58 with Opus 5.6, using the token guesses from step 3. Recalculate with measured tokens before running.

**How to verify.** Each variant has the same respondents and questions. The table can be regenerated from the cache without API calls.

**Done when**
- [ ] Updated cost approved
- [ ] The 20 trial respondents are excluded
- [ ] All variants run
- [ ] Results table with confidence intervals saved
- [ ] Plots saved
- [ ] Text written: what the numbers say and what they do not say
- [ ] Commit

---

## Step 7: Concept ranking test

**Purpose.** Companies rarely ask "what is the exact score?". They ask "which idea is best?". Personas could have wrong absolute scores and still rank ideas correctly, which would make them useful.

**Concepts**
- *Concept test*: showing product ideas to consumers and measuring which they prefer.
- *Aggregate ranking*: one ranking for the whole group, for example from the average rank of each item.
- *Spearman correlation*: compares two rankings. 1 means the same order, 0 means no relation and -1 means reversed order.

**Data.** GSS 2022 asked respondents to rank five qualities by importance for a child to learn: to obey, to be well liked, to think for oneself, to work hard and to help others. This gives real rankings from the same survey. These variables must not be persona inputs.

**Limit.** Five items can be ordered in only 120 ways, so one high correlation is weak evidence. It is also not a product concept test. Before this step we decide whether to add a longer list of items.

**What I implement.** `aggregate_ranking` and `spearman` in `src/personas/ranking.py`.

**What you provide.** Stubs, tests with known rankings, the ranking prompt with structured output and a run script.

**Cost estimate.** 300 respondents x 1 ranking call x 3 LLM variants = 900 calls, about $0.15 with Haiku 5.5.

**How to verify.** The tests pass for identical, reversed and partly mixed rankings. Every synthetic ranking contains each item exactly once.

**Done when**
- [ ] Item list decided
- [ ] Cost approved
- [ ] Tests pass
- [ ] Synthetic and real rankings compared per variant
- [ ] Short text on what this says about concept tests
- [ ] Commit

---

## Step 8: Chat interface

**Purpose.** The thesis should deliver a prototype application. A chat makes personas concrete for people who do not read tables. It is a demonstration, not evidence: a convincing conversation does not mean that the persona is accurate.

**Concepts**
- *Streamlit*: a Python library that turns a script into a small web app.
- *System prompt*: instructions that apply to the whole conversation. The persona description goes here.
- *Conversation history*: the API does not remember earlier messages, so the app sends the earlier messages with each request.
- *Session state*: where Streamlit keeps values between clicks, since it reruns the script on every action.

**What I implement.** `build_chat_request(persona, history, user_message)` in `src/personas/chat.py`.

**What you provide.** The Streamlit page in `app/chat.py`, the stub and a test.

**Cost estimate.** One call per message. Below $0.01 per message with Haiku 5.5 for short chats.

**How to verify.** The test passes. The persona remembers something said three messages earlier. Switching persona starts an empty conversation.

**Done when**
- [ ] Persona can be selected
- [ ] Chat works with history
- [ ] Test passes
- [ ] Commit

---

## Step 9: Retrieval

**Purpose.** Much consumer insight exists as reports, not tables. This step lets a persona use text documents, as it would with the partner company's reports.

**Concepts**
- *Embedding*: a list of numbers representing a text, made so that texts with similar meaning get similar lists.
- *Cosine similarity*: compares the direction of two embeddings. 1 means the same direction.
- *Nearest-neighbour search*: find the stored embeddings most similar to that of the question.
- *Chunk*: a short piece of a document. Search works on chunks because a whole report covers too many topics.
- *RAG (retrieval-augmented generation)*: find relevant chunks first, then put them in the prompt so the LLM can use them.

**What I implement.** `chunk_text`, `cosine_similarity` and `retrieve` in `src/personas/retrieval.py`.

**What you provide.** A few invented insight reports, an embedding wrapper, stubs and tests. The Claude API has no embedding model of its own, so we choose one before this step. Suggestion: a model that runs locally, because documents then stay on the computer during search. Retrieved chunks are still sent to the LLM.

**Cost estimate.** Local embeddings cost nothing. Chat calls cost slightly more than in step 8 because the prompt is longer.

**How to verify.** The tests pass. For five questions with a known source, the correct chunk is among the top three. The chat answers a question that only a report can answer.

**Done when**
- [ ] Embedding model chosen
- [ ] Tests pass
- [ ] Five known questions find the correct source
- [ ] Chat uses the retrieved text
- [ ] Commit

---

## Glossary
New terms are added when they first appear.

| Term | Meaning | Step |
|---|---|---|
| Accuracy | Share of answers that match exactly | 5 |
| Aggregate ranking | One ranking for a whole group | 7 |
| API | A defined way for one program to use another, here the LLM service | 0 |
| API key | Secret string that identifies the account that pays for API use | 0 |
| Baseline | Simple method that a better method must beat | 4 |
| Bootstrap | Resampling respondents with replacement to see how much a metric varies | 6 |
| Cache | Saved results that are reused instead of computed again | 3 |
| Categorical variable | Variable whose values are names without order | 1 |
| Chunk | Short piece of a document used for search | 9 |
| Codebook | Document listing every survey variable and its answers | 1 |
| Concept test | Measuring which product ideas consumers prefer | 7 |
| Confidence interval | Range showing how uncertain a number is | 6 |
| Conversation history | Earlier messages sent again with each request | 8 |
| Cosine similarity | Similarity of two embeddings based on direction | 9 |
| Demographics | Background facts such as age and education | 2 |
| Distribution | How often each answer occurs in a group | 5 |
| Distribution collapse | Synthetic answers vary less than real answers | 5 |
| Embedding | List of numbers representing the meaning of a text | 9 |
| .env file | Local file with secrets that is never committed | 0 |
| Leakage | The input reveals the answer to be predicted | 2 |
| Likert scale | Ordered answer scale for agreement | 1 |
| LLM | Large language model, a program trained on text that predicts and writes text | 0 |
| Mean absolute error | Average number of scale steps between two answers | 5 |
| Memorisation risk | The model may recall published results instead of simulating people | 6 |
| Missing value | No usable answer | 1 |
| Nearest-neighbour search | Finding the stored items most similar to a query | 9 |
| Ordinal variable | Variable whose values have an order but not equal distances | 1 |
| Parsing | Turning a response into a usable value | 3 |
| Persona variant | One design for the persona description | 2 |
| Prompt | Text sent to the LLM | 2 |
| Prompt sensitivity | How much answers change with wording | 5 |
| RAG | Finding relevant text and adding it to the prompt | 9 |
| Random seed | Start value that makes random results repeatable | 4 |
| Respondent | One person who answered the survey | 1 |
| Sample size | Number of respondents used | 6 |
| Session state | Values Streamlit keeps between clicks | 8 |
| Spearman correlation | Agreement between two rankings, from -1 to 1 | 7 |
| Split ballot | Different respondents get different question sets | 1 |
| Spread ratio | Synthetic standard deviation divided by real | 5 |
| Stability | How often a repeated question gets the same answer | 5 |
| Standard deviation | Square root of the variance | 5 |
| Streamlit | Python library for small web apps | 8 |
| Structured output | Response forced into a fixed format | 3 |
| Survey weight | How many people in the population a respondent stands for | 1 |
| Synthetic persona | LLM that answers as a described person | 0 |
| System prompt | Instructions for the whole conversation | 8 |
| Temperature | Setting for how random the choice of the next token is | 3 |
| Thinking tokens | Internal text produced before the answer, billed as output | 3 |
| Token | Unit of text an LLM reads and writes | 3 |
| Unit test | Small program that checks one function | 0 |
| uv | Tool for Python environments and package versions | 0 |
| Variable | One survey question or property | 1 |
| Variance | Average squared distance from the mean | 5 |
| Virtual environment | Private set of Python packages for one project | 0 |
| Wasserstein distance | Least work needed to turn one distribution into another | 5 |
