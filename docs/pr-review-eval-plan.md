# Eval plan: make `bobs-pr-review` cheaper, measured one change at a time

**Status:** plan only. Nothing in the plugin or the harness has been changed yet.
**Date:** 2026-11-22
**Plugin:** `plugins/bobs-pr-review/` (formerly `isoft-pre-pr-review`, renamed in commit `f9bad7f`)
**Supersedes the "what to do next" parts of:** `docs/handoff-pr-review-efficiency.md` and
`docs/review-token-cost-handoff.md`. Read those for the evidence behind each change. This doc is the
order of work and the scorecard.

---

## 1. Goal and rules

Cut the token cost of one review run without losing review quality. Prove each saving with an eval run,
not a guess.

Rules for every round:

- **One variable per round.** If two things change at once, you can't tell which one moved the number.
- **Show the edit before applying it.** The user reviews every change.
- **Same fixture, same scorecard, every round.** A round counts only if its numbers sit next to Round 0's.
- **Quality is a gate, not a nice-to-have.** If a round loses a planted defect or adds a false finding, revert
  it, even if it saved tokens.

---

## 2. Where the cost is today

From the clean baseline in `docs/review-token-cost-handoff.md` (another repo, Opus 5.5, all four reviewers):

| Cost | Size | Where it comes from |
| --- | --- | --- |
| Reviewer starting overhead | ~44k cache-write tokens **per reviewer**, ~177k total | Every subagent loads the system prompt, every tool schema (all MCP servers), the skills list, and CLAUDE.md before reading any code. The four start at once, so none reuses another's cache. |
| Orchestrator re-typing prompts | ~5k **output** tokens on Opus | `SKILL.md:127` tells it to paste each reviewer file into the `Task` prompt. A tool argument can only be filled by the model writing it out again. |
| Diff read four times | ~16k × 4 | Each reviewer runs its own `git diff`. |
| Extra verification calls | Each call re-reads ~60k of context | Reviewers make many small `Bash` checks. |
| Assembler model | Whatever the session uses | Reviewer results arrive as a new turn, and that turn runs on the session's model. A Haiku assembler reworded findings in the sibling skill. |

Why the starting overhead is so large: today's reviewers use `subagent_type: general-purpose`
(`SKILL.md:125`). That agent type gets **every** tool. In this user's setup, "every tool" includes Atlassian, Gmail,
Drive, Shopify, ITrack and more. Each one is a JSON schema the reviewer reads before it starts.

---

## 3. The scorecard (measured every round)

| # | Metric | Source | Why it matters |
| --- | --- | --- | --- |
| 1 | First-call cache-write tokens, per reviewer | `usage-calls.mjs` (see section 5) | Measures the ~44k overhead directly. |
| 2 | Orchestrator output tokens | `analyze.mjs` section 2 (`modelUsage`) | Measures re-typing. |
| 3 | Total cost per run, mean of the arm | `analyze.mjs` section 2 | The bottom line. |
| 4 | Model that ran each reviewer, and the model that wrote the report | `analyze.mjs` sections 1–2 | Confirms the model choice holds. |
| 5 | Both planted defects found (off-by-one at `src/users.js:3`, string-built SQL at `src/users.js:9`) | Report file | Quality gate. |
| 6 | No new false findings vs. Round 0 | Report file, read by hand | Quality gate. |
| 7 | Reviewer lines intact in the report | `analyze.mjs` section 4, after the fix in 4b | Measures "verbatim". |

Expected, but not a problem: after Round 1, `analyze.mjs` section 3 ("prompt fidelity") reads near 0%. That's
because prompts will no longer contain the reviewer file at all.

---

## 4. Harness prep (do before Round 0)

The harness lives outside this repo, in `C:\Users\kc0hw\Documents\ai-pr-review-evidence\scripts\`. It was built for the
sibling skill `ai-workflow:ai-pr-review`. It needs four fixes before its numbers mean anything for this skill.

### 4a. Allow the report write

`run-experiment.sh:23` allows `Read Grep Glob Agent Skill "Bash(git *)"`. This skill **writes** its report to
`docs/reviews/YYYY-MM-DD-<branch>-review.md` (`SKILL.md:195`). Without `Write` in the allowed list, a headless run
cannot write that report. Add `Write` (and `Edit` if the skill needs it), then check that run 1 really produced the
file.

### 4b. Keep the report file

The fixture repo is deleted after each run. Add one line after `run-experiment.sh:29`, before the deletion:

```bash
cp "$FIX"/docs/reviews/*.md "$d/report.md" 2>/dev/null || true   # keep the report for scoring
```

Then point `analyze.mjs:91` at `runs/<sid>/report.md` when it exists, and fall back to `result.result` when it doesn't.
Without this, section 4 under-counts, because the report is not in the session's final message.

### 4c. Add the first-call metric

`analyze.mjs` does not report each reviewer's first API call. Either:

- run `usage-calls.mjs` (from the `claude-generated-utility-scripts` repo, folder `claude-session-usage/`) on each
  `runs/<sid>/` copy, or
- add a small section 5 to `analyze.mjs`: for each `subagents/agent-*.jsonl`, take the first assistant line's
  `message.usage.cache_creation_input_tokens`. Count each `message.id` once, because one response can span several
  lines.

The second option is preferred, because it puts every metric in one `TABLES.md`.

### 4d. Match the real environment

The ~44k overhead depends on which MCP servers and plugins load. A headless `claude -p` run loads the user's MCP
config, but may not load the same plugins as a normal VS Code session. Before Round 0, compare one headless
reviewer's first call with the 44k figure. If it is much smaller, the harness is not loading the real setup, and Round 1
will look less impressive than it really is. Record what was loaded in the results.

### Harmless quirks

- `run-experiment.sh:22` appends `base=main`. This skill takes no argument. That's harmless: the fixture has no
  `origin`, so Step 2 falls back to the local `main`.
- `analyze.mjs` finds reviewers by the words Security / Potential / Bugs / Tests / Documentation in each subagent's
  description. Keep those words in the new agent descriptions.
- Keep `pr-review-runs/` out of git.

---

## 5. Rounds

Each round is 6 runs: 3 under a Haiku session and 3 under an Opus session. Each run costs about $0.65–$2.10 and is
capped at $5. So a round is roughly $5–$13.

```bash
E=/c/Users/kc0hw/Documents/ai-pr-review-evidence/scripts
OUT=./pr-review-runs/round-N
bash $E/run-experiment.sh "$PWD/plugins/bobs-pr-review" /bobs-pr-review:bobs-pr-review $OUT \
  haiku haiku 3  opus opus 3
mkdir -p $OUT/reviewers && cp plugins/bobs-pr-review/skills/bobs-pr-review/reviewers/*.md $OUT/reviewers/
node $E/analyze.mjs $OUT      # writes $OUT/TABLES.md
```

### Round 0: Baseline

**Change:** none.
**Purpose:** this skill's own numbers. The figures in section 2 come from a different repo and a sibling skill.
**Record:** every scorecard metric. Copy them into the results table in section 7.

### Round 1: Defined agents, tool allowlist, no model pin

**Change:** move each `reviewers/<name>.md` into `plugins/bobs-pr-review/agents/<name>-reviewer.md` with this
frontmatter. Leave the body unchanged.

```markdown
---
name: security-reviewer
description: 'Security reviewer for bobs-pr-review. Only dispatched by that skill; do not use directly.'
tools: Read, Grep, Glob, Bash
---

<current body of reviewers/security.md, unchanged>
```

Then rewrite Step 5 (`SKILL.md:118-127`) so it dispatches by agent name and passes only the shared context block:

| Reviewer | `subagent_type` |
| --- | --- |
| Security Issues | `bobs-pr-review:security-reviewer` |
| Potential Bugs | `bobs-pr-review:bugs-reviewer` |
| Tests | `bobs-pr-review:tests-reviewer` |
| Documentation | `bobs-pr-review:documentation-reviewer` |

Also rename `Task` to `Agent` in the skill text. `Task` is the old name of the same tool.

**Deliberately left out:** `model:`. Leaving it out means the reviewers still run on the session model, as in Round 0.
So this round measures only the savings from the tool allowlist and from not re-typing prompts.

**Expect:** metric 1 drops sharply, because the MCP tool schemas stop loading. Metric 2 drops, because nothing is
re-typed. Metrics 5–6 hold.

**Check while here:**

- Does the skills list still load into a defined agent? Compare first-call sizes to find out.
- Does `tools:` accept `Bash(git *)` to block other shell commands? Check https://code.claude.com/docs/en/sub-agents.
  If it works, it's a safety win. Treat it as its own small round, so it doesn't blur Round 1's numbers.
- Agent `description` fields sit in the agent list of every session where the plugin is on. Keep them short, and
  follow this repo's single-line, single-quoted description rule (`CLAUDE.md`).

### Round 2: Pin reviewer models

**Change:** add `model:` to the agent frontmatter. Start with `sonnet` on Tests and Documentation. Keep Security and
Bugs on `opus`. Don't pass `model` on the `Agent` call: a per-call value outranks the frontmatter, and the agent file
should be the single source of truth.

**Expect:** metric 3 drops. Metric 4 shows the pinned models under both session arms.
**Watch:** metric 6, closely, for the Bugs reviewer. If quality holds, try a follow-up round with Bugs on `sonnet`.

### Round 3: Write the diff once

**Change:** the orchestrator writes `git diff <base>...HEAD` to a temp file outside the repo. It passes the path in
the shared context block. Reviewers read the file instead of each running `git diff`.

**Expect:** a small drop in reviewer tool calls and in their second-call size.

**Related:** a script could also number every line and drop lockfiles when writing this file. That targets line-number
drift as well as cost. See ideas 2 and 3 in `docs/pr-agent-ideas-handoff.md` before choosing whether to fold them in
here or run them as a separate round.

### Round 4: Script assembly

**Change:** each reviewer writes its section to `<tempdir>/<reviewer>.md`. A bundled `.mjs` script joins the sections
and computes the counts and the verdict. This is Option A in `docs/handoff-pr-review-efficiency.md`, section 2. Check
the `scriptify-rewrite-pr-reviewer` branch first, because it may already head this way.

**Trade-off:** reviewers need `Write` in `tools:` to write their section, and that lets them modify the repo. Write to a
temp dir passed in the shared block, outside the repo, to limit the risk.

**Expect:** metric 7 at 100% every run. The report is no longer written by the session's model.

### Round 5 (optional): Limit verification calls

**Change:** tell reviewers to batch their confirming reads into one or two tool calls.
**Expect:** fewer reviewer API calls. Each call saved avoids re-reading ~60k of context.

---

## 6. Not covered by these evals

- **The GitHub Action path.** The fixture has no remote, so posting comments is never exercised. Test it separately
  on a real PR after the rounds.
- **Which model the Action uses.** That decides the reviewer models in CI until Round 2 lands.
- **Statistical confidence.** One small fixture, 3 runs per arm. Treat the rates as signals.
- **Settings-level savings.** Turning off unused MCP servers and plugins in a project's `.claude/settings.json` also
  shrinks the overhead. That change belongs to the consuming project, not this plugin, so it isn't a round here.

---

## 7. Results (fill in as rounds finish)

| Round | Change | Reviewer first call (avg) | Orchestrator output | $/run (haiku / opus) | Defects found | False findings | Keep? |
| --- | --- | --: | --: | --: | --- | --- | --- |
| 0 | Baseline | | | | | | n/a |
| 1 | Defined agents, no model | | | | | | |
| 2 | Pinned models | | | | | | |
| 3 | Diff once | | | | | | |
| 4 | Script assembly | | | | | | |
