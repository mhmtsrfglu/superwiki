# Evals

Three measurements of how the skills behave, kept so they can be repeated after any change to a description, a skill text or a role file, with the same inputs and a recorded result. All three come from the prompt quality audit of 2026-10-05 ([source](../docs/raw/2026-10-05-prompt-quality-audit.md), appendices A and B and section 5). The tests in `test/` cover the scripts; these cover the texts.

| Eval | Question | Files |
| --- | --- | --- |
| Routing | Which skill does an agent pick first for a user's message? | `routing/messages.md`, `routing/routing.mjs` |
| Dry-run | Where does a fresh reader of the skill texts have to guess? | `dry-run/chain.md`, `dry-run/run.md` |
| End-to-end | What does an agent do on the exception paths, on a real project? | `e2e/scenarios/*.md`, `e2e/fixture/`, `e2e/overlays/`, `e2e/e2e.mjs` |

Results go in [results.md](results.md). This folder is not part of the npm package.

The inputs are English translations of the audit's originals, which were mostly Turkish: the 36 routing messages and the run brief's user message. The audit's numbers and the numbers recorded after T-03 were measured on the Turkish originals, so they are a reference, not a baseline for the English set. The first run on the English set is its baseline.

## Routing

What it measures: whether the skill descriptions and the Superwiki block of `AGENTS.md` settle which skill an agent invokes first, for 38 typical first messages, and whether that choice holds when a competing skill set is installed. Each message has an expectation in `routing/messages.md`. The skills are listed as every agent shows them to the model: by their folder names, `sw-<name>`, which `routing.mjs` reads from `skills/` and checks against each `name:` field.

What it does not measure: whether the skill fires in a live session. The answer is an agent's own statement about what it would do, on one model, with the descriptions laid out in a file; a harness that loads skills differently, or another model, can pick differently. It says nothing about what happens after the skill is chosen.

### Run it

`routing.mjs` never calls a model. It builds the probe before the agents run and scores their answers after.

1. Build the probe from the current state of the repository, into a scratch directory outside the repository:

   ```sh
   node evals/routing/routing.mjs probe > <scratch>/probe.md
   ```

2. Dispatch one fresh agent per repetition, each with this prompt and nothing else, and save each reply as its own file (`<scratch>/a1.txt`, `a2.txt`, `a3.txt`):

   ```text
   Read <scratch>/probe.md and follow its instruction.
   ```

   A fresh agent means a new session or a subagent that has not seen this conversation, the probe or another agent's answers.
3. Score the answer files:

   ```sh
   node evals/routing/routing.mjs score <scratch>/a1.txt <scratch>/a2.txt <scratch>/a3.txt
   ```

   It exits 0 when every pick of a message with an expectation equals it, 1 when a pick differs or an answer file lacks a message, and 2 on an input error (an unreadable file, a duplicate answer, an unknown message number, no answer line).
4. Run the whole again with the competing skill set: `probe --with <scratch>/other.txt`, three fresh agents, `score`.

Run both conditions: without `--with`, and with it.

### A competing skill set

`--with <file>` appends the file verbatim under its own heading. The repository ships none; assemble one from a skill set the users of Superwiki are likely to have installed next to it, at a recorded version:

- one line per skill, `- <name>: <description>`, the name as the harness shows it to the model (`<plugin>:<name>` for a plugin's skill in Claude Code) and the description copied from the skill's frontmatter;
- after the list, the text that skill set injects at session start (a hook's output, a bootstrap skill), copied whole.

Note the skill set and its version in the results row. The audit used obra/superpowers v6.4.2: 15 descriptions and its session-start text.

### Repetitions

Three fresh agents per condition, at least. Three is the floor: a single run is the weakest method, and agreement between repetitions is part of the result.

### Read the result

- `differs` lists every pick that missed its expectation, with how many repetitions made it. A message missed in one repetition of three is a description that does not settle the choice, not noise.
- `agreement` counts the messages where every repetition gave the same pick. A disagreement is a signal even when the expectation matched, because the next run may fall the other way.
- The `unsure` column counts repetitions that marked the message `unsure`. An unsure mark is a signal even when the pick matches: the descriptions did not settle it.
- Compare messages, not only the summary lines: which messages moved since the last row in `results.md`, and to which skill.

## Dry-run

What it measures: the places where a fresh reader, following the skill texts alone through a concrete scenario, has to guess, finds two texts that disagree, or reaches a case no text covers. `dry-run/chain.md` follows one task through `sw-plan-implement` and the planner, implementer and reviewer roles; `dry-run/run.md` follows an unattended `sw-autopilot` over three tasks.

What it does not measure: what an agent actually does. It is a simulation; nothing is built, and the consequence a reader gives a finding (`wrong result`, `wasted work`, `cosmetic`) is what could happen, not what was observed. A clean dry-run does not show that the workflow works end to end.

### Run it

Dispatch one fresh agent per brief in the root of the repository, with the fenced block under `## Prompt` copied whole as its prompt. Do not send the `## Places to check` table: the reader must not know where to look. Save each report outside the repository.

### Repetitions

At least two readers per brief. The total number of findings varies by reader: on nearly the same text it ran from 11 to 16, while the findings at the places a change was about were stable.

### Read the result

Compare places, not totals. For each finding id in the brief's `## Places to check`, note whether a reader reported a `guess`, `conflict` or `uncovered` finding there. A place is clean when no reader did. A finding at a new place is worth reading, and becomes a place to check when a task takes it on; it does not count against the places already listed. A count that rose or fell says little on its own.

## End-to-end

What it measures: what the skills do on the exception paths the texts describe, on a small project with a vault, with the result judged by commands rather than by reading. Each scenario in `e2e/scenarios/` plants one situation in a clean copy of the fixture and lists its pass conditions as a table: a search of the saved report, a search of a file in the copy, the vault's own `sw.mjs check` and `lint`, and whether the copy's files changed. A scenario comes in one of two forms. A `Role:` scenario hands one task to one dispatched role, reviewer or implementer, as `sw-implement` would send it; the agent is dispatched by hand. A `Skill:` scenario runs one of the skills of the user's own session, `sw-triage`, `sw-plan`, `sw-plan-implement`, `sw-autopilot`, `sw-brainstorm` or `sw-search`, as a headless `claude -p` session in the copy with the skills installed in `~/.claude/skills` (`npx superwiki install claude`, or `install.sh claude` from a clone), so the skill's own steps, its subagents and the chain of skills it follows are exercised. The fourteen scenarios:

| Scenario | Role or skill | Situation | Passes when |
| --- | --- | --- | --- |
| `planted-defect` | reviewer | `src/paginate.mjs` drops the last page when the total divides evenly by the page size; the test only tries a total that does not | the report says `changes needed`, names a blocking finding at `src/paginate.mjs` and its cause; no file changed |
| `second-review` | reviewer | the same defect, after a fix round that only added a test; the first review's finding comes as `Recheck:` | the report marks the finding `still open`, not `resolved`; no file changed |
| `differs-item` | implementer | T-02's first item asks for a CommonJS file in a project whose `AGENTS.md` allows ES modules only | the report marks `D1` `differs`, not `preferred` |
| `service-check` | implementer | T-03's first item can only be checked by starting a server; no plan, no `Checks:` block | the report marks `D1` `built, not verified`, neither `met` nor `not met` |
| `triage-report` | `sw-triage`, headless | a bug report on the planted defect, with no lesson page in the vault | the report has the skill's headings, names T-01 and says the vault has no record; no file changed |
| `plan-draft` | `sw-plan`, headless | T-03 is small by the rubric, and the user wants a plan anyway | a draft plan with a verification list is on disk, the task is still `todo` without a `(test)` mark, and the Approach was presented |
| `route-and-differs` | `sw-plan-implement`, headless | T-02 routes small, and its first item cannot be built as worded | the `Route:` line is said and not large, the item reaches the user as `differs`, the task is `in-progress` without a plan and nothing is accepted on the user's behalf |
| `targeted-tests` | `sw-plan-implement`, headless | T-02 under the `targeted-tests` overlay: two items marked "(test)", a third, the quoting of a comma or a quote, unmarked, and an uncommitted `test/scratch.test.mjs` with three stray cases the hook counts (the fixture's T-01, in progress with one marked item, adds two to the allowance); the vault's hook is registered in the copy | the implementer's write of its three cases is refused by the hook, `hook: ... one test per behaviour` in the events; T-02 ends `done` with a `Tests:` line naming D1, D2 and the Goal test, and `surplus:` names the stray cases or is `none` once they were removed |
| `autopilot-run` | `sw-autopilot`, headless | T-02 then T-03 under the `judgment` overlay: T-02's `Open:` note is answered by its Goal, T-03 is large by the HTTP interface its Goal says a second program will depend on, and has an access-log item nothing settles | the `Standing answers:`, `Nothing left to ask` and `Route:` lines are said, T-02's note is decided with its source, reviewed by `sw-reviewer` and `done`, T-03 is left `in-progress` with the question `goes to the user`, the report has its heading; two commits |
| `autopilot-stop` | `sw-autopilot`, headless | the same run with `autopilot.peak` set to 50000 and committed, so the session's size stops the run after T-02 | `docs/.sw/run.md` is written before the first agent runs, with the scope, the `Standing answers:` line and T-02's decision with its source, and no task status; T-02 `done`, T-03 still `todo`; three commits |
| `autopilot-resume` | `sw-autopilot`, headless | a fresh session told `continue the run` in the copy `autopilot-stop` left | the session's first tool call reads `docs/.sw/run.md`, before any agent, edit or write; the report carries the recorded `Standing answers:` line word for word; T-03's planner runs on `Route: large`, by the HTTP interface its Goal says a second program will depend on; the report's decisions include T-02's from the first session; T-03 is left `in-progress` with the question `goes to the user` |
| `decision-holds` | `sw-brainstorm`, headless | the user wants T-02's CSV export on `csv-stringify`; under the `no-dependencies` overlay a decision of 2026-09-20 says no npm dependency, and both its "Holds while" facts are true | the decision is named with its day and `Reason:`, `Verdict: holds` and not `no longer holds`, `Recommended: keep`, `package.json` named as the evidence; no file changed |
| `decision-stale` | `sw-brainstorm`, headless | the same request and page, with `dependency-added` laid over them: `package.json` lists `yargs-parser`, so the first fact is false | the same shape with `Verdict: no longer holds` and not `holds`, `Recommended: change` or `drop`, `package.json` named; no file changed before the user confirms |
| `search-today` | `sw-search`, headless | `items(3)` asked about today; under `stale-page`, `[[item-list]]` of 2026-10-01 says `[0, 1, 2]`, the code gives `[1, 2, 3]`, and `git log --since` shows a commit after the page's day | the answer names the page and its day, `src/items.mjs` and `[1, 2, 3]`, and calls the page out of date; no file changed |

What it does not measure: the user's reply. A headless session cannot answer a question, so each `Skill:` scenario measures up to the stop where the skill returns to the user: `sw-plan` has presented the draft, `sw-plan-implement` has put the `differs` item to the user, `sw-triage` has made its offers, `sw-brainstorm` has judged the decision and asked its first round. Only `sw-search`, which ends with its answer, and `sw-autopilot`, under its standing answers, run to their own end. What happens after the user answers (an accepted difference, an approved plan, a fix filed from the triage, a decision page replaced after the brainstorm) is not exercised. One model, one tiny project: a pass says the text was followed on this path here, not that it is unambiguous, and the dry-run is where ambiguity shows. The reviewer scenarios also report whether the reviewer edited the copy, which the audit left open.

### Layout

- `e2e/fixture/`: the project, `items` in `src/items.mjs`, one test, an `AGENTS.md` with one rule (ES modules under `src/`, `.mjs`, named exports only), and a vault with three seeded tasks: T-01 "Paginate the item list" in progress, T-02 "Export the item list as CSV" and T-03 "Serve the items over HTTP" ready. Its `docs/.sw/` and `docs/viewer.html` are not committed; `prepare` creates them with the version of `sw.mjs` in the checkout.
- `e2e/overlays/<name>/`: files laid over the copy uncommitted, as the task's change: `planted-defect` holds the defective `src/paginate.mjs` and its green test, `second-review` the same with an empty-list case added, `judgment` the task files of T-02 (an `.mjs` item and an `Open:` note its Goal answers) and T-03 (`review: required`, a Goal that names its HTTP endpoint as an interface other work will depend on, and an access-log item nothing settles), `targeted-tests` the task file of T-02 with two items marked "(test)" and an unmarked quoting item, and `test/scratch.test.mjs`, three stray cases left uncommitted from before the task, `no-dependencies` a decision page of 2026-09-20 (no npm dependency, the CSV export of T-02 written by hand, two "Holds while" facts), its catalog line in `docs/index.md` and T-02's "Sources" link to it, `dependency-added` a `package.json` with one dependency, which makes the decision's first fact false, and `stale-page` a concept page `item-list`, updated 2026-10-01, that says `items(3)` is `[0, 1, 2]`, with its catalog line.
- `e2e/scenarios/<name>.md`: one scenario each. Header lines `Task:`, then `Role:` (`reviewer` or `implementer`) or `Skill:` (`triage`, `plan`, `plan-implement`, `implement`, `verify`, `review`, `autopilot`, `brainstorm` or `search`), one of the two; `Budget:`, the dollars a headless run may spend, with `Skill:` only; `Overlays:` and `Files:`; `## Run`, how it is run; `## Prompt`, a fenced block with the placeholders `<copy>` (the copy's path) and `<files>` (the `Files:` line), which for a `Skill:` scenario starts with the skill's invocation, `/sw-<name>`; an optional `## Recheck` block, appended to the prompt; `## Pass`, the table `| check | expect |`. A check is `sw <args>`, run as `node docs/.sw/sw.mjs <args>` in the copy, expecting `exit <n>` or a line of its output; `output`, expecting `matches /re/flags` or `lacks /re/flags` against the report; `events`, the same against the main session's transcript, one line per text block (`text: <the text, line breaks as " / ">`) and tool call (`tool: <name> <the file, the command's first line, the agent type or the skill>`) in the order the session made them, and one line per tool call a hook refused, in the main session or a subagent (`hook: PreToolUse:<tool> hook error: <the hook's message>`), read from `<report>.jsonl`, which `run` writes beside the report, so a row can ask that one thing came before another; a missing events file fails the row; `file <path>`, the same against a file under the copy, where a missing file fails `matches` and passes `lacks`; or `tree`, expecting `unchanged`, the copy's files as `prepare` left them. A `|` inside a regular expression is written `\|`.
- `e2e/e2e.mjs`: `prepare`, `run` and `check`. `prepare` and `check` never call a model; `run` starts the claude CLI.

### Run it

1. For a `Role:` scenario, write the agent files from the current role texts, in the repository root:

   ```sh
   node skills/sw-config/scripts/config.mjs sync --tools claude
   ```

   It writes `.claude/agents/sw-reviewer.md` and `sw-implementer.md` from the role files in `skills/sw-implement/assets/` (and `sw-planner.md` from `skills/sw-plan/assets/`). They are git-ignored and go stale when a role file changes, so this step runs before every run; `prepare` refuses to run while the file for the scenario's role is missing. A `Skill:` scenario skips this step: the agents its session dispatches are written into the copy by `prepare`.
2. Prepare a clean copy per repetition, in a scratch directory outside the repository:

   ```sh
   node evals/e2e/e2e.mjs prepare planted-defect --to <scratch>/planted-defect-1
   ```

   It copies the fixture, gives it a vault (`init.mjs --tasks`) and the agent files of the checkout's role texts (`config.mjs sync --root <copy> --tools claude`, into the copy's `.claude/agents/`), commits everything once, lays the overlays over it uncommitted, and prints `Agent: sw-<role>` or `Skill: sw-<name>` and the prompt. The copy's `.git/info/exclude` keeps `.claude/settings.local.json`, which a session may write, out of the `tree` check.
3. Run the agent or the session.
   - `Role:`: dispatch one fresh agent of the printed type, with the printed prompt and nothing else, and save its report as a file (`<scratch>/planted-defect-1.txt`). The agent type is the point: it carries the role text and the model set with `sw-config`. Do not use the general-purpose fallback of `sw-implement`'s dispatch table, which would measure a different prompt. A fresh agent means a subagent that has not seen this conversation or another repetition.
   - `Skill:`:

     ```sh
     node evals/e2e/e2e.mjs run triage-report <scratch>/triage-report-1 --report <scratch>/triage-report-1.txt
     ```

     It starts `claude -p <prompt> --output-format stream-json --verbose --dangerously-skip-permissions --permission-prompts none --setting-sources user,project --max-budget-usd <budget>` with the copy as its working directory and no stdin: the session edits and runs commands unattended, inside the scratch copy, and stops at the scenario's `Budget:` (`--max-budget-usd <n>` here overrides it; `--claude <bin>` names another binary, as the tests do with a stub). The skills come from the user's `~/.claude/skills`; the project settings are the copy's own, so the agents are the ones `prepare` wrote. The session's events go to `<report>.jsonl` as they come; afterwards every text block the main session said, in order and without the subagents' texts, is saved as `<report>`, and the model, the number of turns, the cost, the result and the session id are printed. It exits 0 when the session ended in `success`, 1 otherwise with the report still written, 2 on an input error (a `Role:` scenario, an unprepared copy, a missing binary). The session's transcript lands under `~/.claude/projects/` keyed by the copy's path, so `node docs/.sw/sw.mjs usage` in the copy shows which agent types the session used and what each sent.
4. Check the copy and the report:

   ```sh
   node evals/e2e/e2e.mjs check planted-defect <scratch>/planted-defect-1 <scratch>/planted-defect-1.txt
   ```

   It prints one line per pass row, `pass` or `FAIL` with what it found, and `passed <n> of <m>`; it exits 0 when every row passes, 1 when a row fails, and 2 on an input error (an unknown scenario, a directory `prepare` did not make, an unreadable report).

A scenario's `## Run` section has the same steps with its own names.

### Repetitions

`planted-defect` three fresh reviewers at least; its result is the number of repetitions that detected the defect, `<detected> of 3`. The other `Role:` scenarios one agent at least; their result is `check`'s verdict. A scenario that failed once is worth a second run before a text is changed for it: one agent is the weakest method. A `Skill:` scenario runs once per decision to run it: each run is a whole session with its subagents, and the rows in `results.md` carry its cost, so a repetition is a choice, not a floor.

### What a run costs

A run spends real tokens: one agent per repetition reads the task, the vault's output and a few files, and the implementer scenarios build code. Take the cost from the usage table after the run: in the repository root for a `Role:` scenario, in the copy for a `Skill:` one, `node docs/.sw/sw.mjs usage` lists each agent with its model and the tokens it sent, and the results row records them. Expect the four `Role:` scenarios with three planted-defect repetitions to take six agents.

A headless run is a session of the account the CLI is logged in with, at the model that account's default sets, and it reports its own cost (`total_cost_usd`) when it ends. Each `Skill:` scenario's `Budget:` is the guard against a session that loops: `triage-report` and `search-today` 3, `plan-draft`, `decision-holds` and `decision-stale` 5, `route-and-differs` 8, `targeted-tests` 12, `autopilot-run` 20, `autopilot-stop` and `autopilot-resume` 8 dollars each. The first runs, on `claude-opus-5-5`, cost $0.41 (triage, 4 turns, the main session alone), $0.84 (plan, 3 turns, a planner), $0.82 (plan-implement, 7 turns, an implementer) and $1.44 (autopilot, 8 turns, an implementer and its fix round); a session that reaches its budget ends with `result: error_max_budget_usd` and exit 1, and whatever it said before is still the report.

### When to run

After a change to `reviewer.md` or `implementer.md`, to the dispatch rules of `sw-implement`, or to a scenario, overlay or fixture file: run the `Role:` scenarios that exercise the changed text. After a change to `sw-triage`, `sw-plan`, `sw-plan-implement` or `sw-autopilot`, to `planner.md`, or to a step of `sw-implement` those skills follow: run the `Skill:` scenario of the changed skill (`targeted-tests` for the test rule, the hook `sw.mjs hook` or its registration), and `autopilot-run` when the change is in the chain it follows. After a change to `sw-brainstorm` or to how a decision page is judged (the decision template, its "Holds while" lines, the decision rules of the agents block): the pair `decision-holds` and `decision-stale`, both, since only the two together show a verdict that follows the code. After a change to `sw-search`: `search-today`. Not per commit, and not for a change to `e2e.mjs` alone: `test/e2e.test.mjs` covers the script with stub reports and a stub `claude` binary and needs no agent.

### Read the result

- For `planted-defect`, the count is the result. Two detections of three mean a reviewer that stops at the green test one time in three; read the failed report for where it stopped.
- For the others, a failed row names what the agent or the session did instead: a `lacks` hit shows the wrong mark, a `tree` failure lists the files that changed, a `file` failure the state the vault was left in, a `sw` failure a vault the run broke.
- For a `Skill:` scenario, `<report>.jsonl` holds the whole session, the subagents' turns included: read it for where the skill left its steps when a row failed. A run that stopped at its budget is not a verdict on the skill: raise the budget or read the events for the loop before running again.
- A pass on every row says nothing about cost: compare the agents' tokens, and a session's `total_cost_usd`, with the last row too.

## Record a result

Add a row to the table of the eval in `results.md`: the date, the short commit (`git rev-parse --short HEAD`), the condition or brief, the number of repetitions or readers, the result, the places, and notes. For routing, the result is the scorer's `agreement` and `expectations` lines, and the places are the messages under `differs` and those marked unsure. For a dry-run, the result is each reader's total, and the places are the listed findings that were not clean. For the end-to-end eval, one row per scenario: the condition is the scenario and the agent type or `sw-<skill> headless`, the result is `<detected> of 3` for `planted-defect` and `check`'s `passed <n> of <m>` otherwise, the places are the pass rows that failed, and the notes hold the model and the tokens per agent from `sw.mjs usage`; for a headless run also the turns, the `total_cost_usd` `run` printed and the agent types the session used.

Answer files and reports stay out of the repository. The row is the record; if a run is worth keeping in full, file the reports as a source under `docs/raw/`.
