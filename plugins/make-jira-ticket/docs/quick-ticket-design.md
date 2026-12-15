# make-jira-ticket: quick ticket (tier 1) design

Notes from a design session on 2026-12-14. Nothing here is built yet.

**Status key:** **Decided** = the user chose it. **Proposed** = suggested, not chosen. **Open** = not discussed enough to propose.

Related: [done-state-findings.md](done-state-findings.md) covers checkboxes, Definition of Done and who marks work complete.

## Goal

One skill, two ticket tiers.

| Tier | When | Purpose |
| --- | --- | --- |
| 1. Quick | A bug noticed mid-task, or reported in an external channel. "Create a quick Jira ticket so I can review later." | Enough to triage later. Seconds to file. |
| 2. Detailed | A ticket ready to be worked | Problem, repro, done contract. Handoff to Claude doing the work. |

Work order: tier 1 first. Phase 1 = template, fields, labels. Phase 2 = phrasing and verbosity.

## Template sections

| Section | Tier 1 | Status | Shape |
| --- | --- | --- | --- |
| `## Purpose` | Required | **Decided** | 1-3 sentences that expand the ticket title |
| `## Details` | Required | **Decided** | Short lines. Can be as small as one `Investigate:` lead. |
| `## Steps to Reproduce` | Optional | **Decided** | Numbered steps, then Expected / Actual. Only when already known. |
| `## Definition of Done` | Optional | **Decided** | See done-state-findings.md before choosing its format |
| Background / Context | Not a section | **Proposed** | Fold into Purpose or a link in Details. This is where long tickets come from. |

Minimal valid tier-1 ticket:

```markdown
## Purpose
Order totals on the vendor screen don't match the PO after a line is deleted.

## Details
- Investigate: PO line delete path, likely totals not recalculated
- Found: reported by Jane in #support (link)
```

Candidate lines inside Details (**Proposed**): `Where:` (file:line), `Found:` (task/branch, or reporter + channel + verbatim quote), `Status:` (reproduced / code-read only / reported, unverified), `Investigate:` (a lead, labeled as a guess).

## Enforcement

**Decided (principle):** gates and format rules are enforced by code or hooks, never by prose instructions to Claude. Cautionary example: the `ai-workflow` plugin in the ISoft `claude-plugins` repo puts every gate in prose and needs constant tinkering.

**Proposed design:**

```
ticket-schema.yaml  (required + optional sections)
      │                          │
      ▼                          ▼
PreToolUse hook on            parse-ticket script
createJiraIssue: blocks       later skills use to read
the call if a required        a ticket back into fields
section is missing/empty
```

- **Skill-scoped hook.** Claude Code supports `hooks` in `SKILL.md` frontmatter ([hooks docs](https://code.claude.com/docs/en/hooks.md)). It is active from skill invocation until `/clear` or the end of the conversation, not only while the skill runs.
- **`once: true`** removes the hook after its first passing check, so it gates exactly one ticket. A blocked attempt keeps it in place.
- **Label filter as backstop.** Hook input has no "active skill" field. The script ignores any create call without a `quick-capture` label.
- **Matcher** is a regex: `^mcp__.*__(createJiraIssue|editJiraIssue)$`.
- **Run with `node`**, like `isoft-dev/hooks/block-manual-project-config.mjs` in the ISoft repo (a working deny-with-reason example). The docs say Windows scripts otherwise need PowerShell.
- **Not an option:** hooks in plugin subagent frontmatter. The docs say plugin subagents ignore them.

**Unverified, test before relying on it:**

- Do frontmatter hooks fire for skills shipped inside a plugin? The docs imply yes but don't say so.
- The exact MCP tool name on this machine (claude.ai connector vs. local server).

## Connector facts that affect the hook

Read from the Atlassian connector's tool definitions on 2026-12-14.

| | `createJiraIssue` | `editJiraIssue` |
| --- | --- | --- |
| Required params | `cloudId`, `projectKey`, `summary` (`issueType` described as required) | `cloudId`, `issueIdOrKey` |
| Description | Top-level `description` | Inside `fields` |
| Labels | Top-level `labels` array | Inside `fields`, and the list **replaces** the existing labels |
| `contentFormat` | `markdown` (default) or `html` | `markdown` or `html`. HTML can be disabled per site. |

So the hook reads the ticket from different places on create vs. edit. Starting with create only is simplest.

Tier 1 with no checkboxes can post as plain Markdown. Plain headings read back as Markdown.

## Metadata

| Item | Recommendation | Status |
| --- | --- | --- |
| Label | `quick-capture`. It filters the hook and gives a "to review" Jira filter. | **Proposed** |
| Jira priority field | Leave unset. Put a severity guess in Details if useful. | **Proposed** |
| Issue type | `Bug` for bugs, otherwise `Task` | **Proposed** |
| Claude investigates before filing? | No, or 1-2 lookups at most. Investigation is where wrong facts crept into test runs. | **Proposed** |
| External reports | Quote the reporter verbatim | **Proposed** |

## Template file format

**Proposed:** the reference template is Markdown with one filled example, which Claude copies reliably. A small YAML schema earns its place only as the single definition the hook and parser both read. YAML inside the ticket body was rejected: it renders poorly in Jira and breaks when edited in the UI.

## Phase 2: language (not started)

Candidate rules from reviewing six test runs (`jira-runs/` folder):

- State each fact once. Don't restate Purpose in Details.
- No hedging words ("can", "may", "possibly"). The `Status:` line carries certainty.
- No advice verbs ("Consider", "Also check").
- Only verified facts. Guesses go on an `Investigate:` line.
- No mechanism explanations in tier 1.

Prior art to compare against: the ISoft `claude-plugins` repo, `isoft-dev/skills/jira-ticket` (on `origin/main`), has quick/refine/headless modes. Its calibration tickets (PA-1108, PA-1116) were judged too wordy.
