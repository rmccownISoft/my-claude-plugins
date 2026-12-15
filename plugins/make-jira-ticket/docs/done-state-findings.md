# make-jira-ticket: checkboxes and done-state findings

Research from a session on 2026-12-14, saved for when tier 2 (detailed tickets) needs a Definition of Done. **Nothing here is decided.**

Related: [quick-ticket-design.md](quick-ticket-design.md) for the tier-1 template and hook design.

## The core problem

Two separate problems that look like one:

| Problem | Question |
| --- | --- |
| Technical | Can checkbox state be written and read back reliably through the Atlassian connector? |
| Authority | Who is allowed to mark work done, and can an agent be stopped from marking it itself? |

Fixing the technical side does not fix authority. A Jira checkbox stores only `TODO` or `DONE`. It never records who ticked it.

## Atlassian connector: what it accepts

Read from the connector's own tool definitions on 2026-12-14.

| Tool | Format options | Notes |
| --- | --- | --- |
| `createJiraIssue` / `editJiraIssue` `contentFormat` | `markdown` (default) or `html` | **No `adf` option.** The server converts to ADF (Atlassian Document Format, Jira's internal JSON) itself. |
| `getJiraIssue` `responseContentFormat` | `markdown` (default) or `html` | HTML is "lossless". HTML is forced for bodies with media, panels, expands, statuses, @mentions, layouts, dates or emoji. Check `appliedContentFormat` in the response. |
| `editJiraIssue` with `html` | | "Requires the HTML content-format feature; when it is disabled the call is rejected." |

Checkboxes must be sent as HTML:

```html
<ul data-type="task-list">
	<li data-type="task-item"><input type="checkbox"> Outcome one</li>
</ul>
```

Markdown `- [ ]` sent as `markdown` is stored as literal `[ ]` text (per the ISoft `jira-ticket` skill).

**Unverified:** task lists are not on the "forced HTML" list, so a ticket with checkboxes probably reads back as Markdown `- [ ]` / `- [x]`. `jira-ticket` says it does. Test on a sandbox ticket.

## Atlassian MCP GitHub thread

A user comment (pasted 2026-12-14, not independently verified):

- The v2 endpoint (`mcp.atlassian.com/v2/mcp`) removed `adf` from `responseContentFormat`. This session's connector already matches v2.
- v1 is scheduled to switch to v2 tools on **2027-03-01**. After that, no endpoint returns ADF JSON.
- HTML is a rendering of stored ADF. Completed items show as strike-through, which can't reliably reconstruct check state or `localId`.
- Rich-text edits replace the whole document, so even "flip one box" means a full round-trip.
- Their release-checklist refresh had to become a manual step.

## ISoft `ai-workflow` plugin review

Repo: ISoft `claude-plugins`, `plugins/ai-workflow`. Question asked: are its checkboxes deterministic gates for "done"? **No.**

| Claim | Enforced by |
| --- | --- |
| Flipping a box changes nothing else in the description | Code: `flip_ac_state.py` diffs before/after trees and aborts |
| Only the Acceptance Criteria section is touched | Code: the same script |
| "A box is checked only by a test that ran here and passed" | Prose. The script accepts `--set-done ac-1` with no evidence. |
| Don't flip with a dirty working tree | Prose. The script never checks git. |
| Issue reaches Done only after all criteria are checked | Prose, in the orchestrator's Forward Movement Gate |

Other findings:

- Checkboxes gate only one transition: AI Prep Review → Done. No AI Dev stage reads checkbox state.
- That gate says "a **human** has checked off all criteria", but the verification skill has Claude flip them. Unverifiable as written.
- No hooks. Evals only test which skill triggers, not behavior.
- `flip_ac_state.py` needs ADF input. With the connector at `markdown`/`html` only, it can't run. Its HTML fallback has the reconstruction problem from the GitHub thread.

## ISoft `jira-ticket` skill

Repo: ISoft `claude-plugins`, `plugins/isoft-dev/skills/jira-ticket` (on `origin/main`).

- `scripts/md-to-jira-html.mjs` converts a draft's `- [ ]` list into the HTML task list, then posts with `contentFormat: "html"`. It has tests.
- A `- [ ]` mixed into plain bullets stays literal text. Jira has no mixed lists.
- Its notes on reading back (`getJiraIssue` ignores `html`) may be outdated. Today's tool definition says HTML is returned.

## Options for Definition of Done format

| Option | Write | Read back | Trade-off |
| --- | --- | --- | --- |
| HTML checkboxes | Needs a converter | Probably `- [x]` in Markdown (unverified) | Box state has no author. Conversion code to maintain. |
| Numbered list under `## Definition of Done` | Plain Markdown | Plain Markdown | No tickable boxes in the Jira UI |
| Jira custom field | API field | API field | Needs a Jira admin |

## Authority pattern (proposed for tier 2)

Agents propose, humans or CI decide, hooks enforce the split.

```
Agent                         Human / CI                 Recorded by
posts evidence comment   ──▶  reads it                   comment author
                              merges PR             ──▶  GitHub (review required)
                              moves ticket to Done  ──▶  Jira changelog
agent moves to Done   ✗                             ──▶  PreToolUse hook denies transitionJiraIssue → Done
agent edits DoD       ✗                             ──▶  same hook on editJiraIssue
```

Every "done" signal here carries a name. A checkbox flip is the only one that doesn't.

## Open questions

- [ ] Checkboxes vs. numbered "Definition of Done" list
- [ ] Sandbox test: create a ticket with an HTML task list, tick a box in the UI, read back as Markdown and as HTML
- [ ] Confirm the Done transition ID per project for a deny-Done hook
- [ ] Confirm where description and labels sit in `editJiraIssue` tool input (schema reading says inside `fields`)
