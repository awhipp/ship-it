---
name: ship-it
description: "Conducts one feature through plan, map, spec, tickets, validation, bug triage, implementation, and review of GitHub pull requests, using GitHub issues as the only state. Requires a directive: `ship-it [slug]`, `ship-it #[issue]`, `ship-it \"[idea]\"`, `ship-it preflight`, `ship-it init`, `ship-it version`, `ship-it --version`, or `ship-it -v`. Manual-only: invoke only when the user explicitly types ship-it or /ship-it."
compatibility: Git repository, GitHub CLI (gh) 2.94.0 or later, and a cross-platform shell.
disable-model-invocation: true
---

# Ship It

Conduct one feature through **Plan → Spec → Tickets → Implement → Review**.
GitHub issues, labels, and the branch hold all state, and each run derives its next action from them.
References live in `references/` (folder omitted below).

## Hard rules

1. **Never guess.** Ask the user when a fact on scope, observable behavior, or irreversible architecture is missing. Only `slice` auto-resolves reversible slice-local defaults (`isolation.md#context-packets`).
2. **Never verify your own work.** Validation and review run in a fresh context per `isolation.md`.
3. **Run every boundary to its exit halt.** Loop until a row halts or needs the user. The developer approves Boundaries 1 and 2 via `ship-it <slug>`, and Boundary 3 by merging.
4. **Never merge a pull request.**
5. **Write every artifact per `writing.md`.**

## 1. Read the directive

Only the invocation text counts. Ignore earlier conversation when choosing the feature.

| Directive | Meaning |
| :--- | :--- |
| `ship-it <slug>` | Resume the feature with `<slug>`. |
| `ship-it #<n>` | `gh issue view <n> --json title,body,labels`: a `[<slug>]` prefix with a `ship-it:` label resumes `<slug>`. Otherwise `#<n>` is the spec's source idea. |
| `ship-it "<idea>"` | Start a new feature. |
| `ship-it preflight` or `init` | Run `preflight.md` and stop. |
| `ship-it version`, `--version`, or `-v` | Run only Check 0 in `preflight.md`, report the version, and halt. |

Without a directive, ask and stop without running `gh`.
When `ship-it <slug>` matches no issue, report the miss, ask for an idea, and stop.
A new feature (idea or source issue) runs `plan.md#intake` before routing.

## 2. Query state

Keep an in-run snapshot of `[<slug>]`-prefixed issues, branch pull requests, and cached comments (`verify.md#comment-cache`), and discard it at every halt or turn end. Run the full query at start, on resume, at `verify.md#cap-halt`, and on **Conflict**:

```shell
gh issue list --search "[<slug>] in:title" --state all --limit 100 --json number,title,labels,assignees,state,stateReason,blockedBy
gh pr list --head "<branch>" --state all --json number,state,url
```

- **Truncation**: At 100 results, warn per `writing.md#bounded-search-truncation`, rerun once per label (`ship-it:map`, `spec`, `ticket`, `bug`, `research`, `prototype`, `grilling`, `task`) with `--label`, and merge by number. Halt if a rerun hits 100.
- **Fresh reads**: After non-halting steps, refresh conductor-touched issues and `Issues:` via `gh issue view <n> --json number,title,labels,assignees,state,stateReason,blockedBy`. After `Target: ticket-set`, take `<spec>` labels from step 1 of `verify.md#verdict-cross-check` and open `ticket_set` labels from its list query, instead of refreshing those issues with `gh issue view`. Overlay fresh reads when full queries lag after edits. Keep `[<slug>]`-prefixed entries and unprefixed issues entering Row 9 (`tickets.md#pre-validation-gate`).
- **Conflict**: Re-query once in full when `Issues:` names an unknown issue (outside new `slice` or `final-review` tickets) or a fresh read contradicts a non-verification postcondition. **Halt** as `failed` if the mismatch persists.
- **Predicates**: Partition issues by label into `map`, `spec`, `ticket`, and `bug`. `ticket_set` holds `ship-it:ticket` issues, `unprepared_bugs` holds open `ship-it:bug` issues lacking `ship-it:ticket`, and `frontier_ticket` is the lowest-numbered open `ticket_set` issue whose blockers are all `CLOSED`. Evaluate `unsynced_tickets` lazily only when Rows 1–13 miss and the branch pull request is `OPEN` ([definition](references/implement.md#pull-request-sync)).
- **Branch and pull requests**: Read `<branch>` once from `<spec>` `## Source`. Run `gh pr list` only when `<branch>` is known and after `close-out` before halting. Prefer `MERGED` over `OPEN` over `CLOSED` (`CLOSED` means unmerged).
- **Errors**: On query failure, run `preflight.md` (which halts). Never treat a failed query as empty, which duplicates Row 1 or Row 4 artifacts. Retry transient writes once per `preflight.md#shell-conventions`.

## Reference index

Load only the active row's files and sections (resumes skip `#intake`). In Tier 1, pass subagent files (`isolation.md#actions`) in the packet instead.

| File | Load when |
| :--- | :--- |
| [isolation.md](references/isolation.md) | Every run (`Actions` maps sections). |
| [writing.md](references/writing.md) | Every run. |
| [plan.md](references/plan.md) | `#intake` for a new feature; map sections on Rows 1–2; `#spec`, `#spec-remediation` on Rows 1, 4, 5. |
| [tickets.md](references/tickets.md) | Rows 6, 8–10, and Row 11 blocker checks. |
| [verify.md](references/verify.md) | `#gate-control` on Rows 5–7, 9, 11 (Steps 3–5), 12, and § 4 comments; target sections in Tier 2 only. |
| [implement.md](references/implement.md) | `#frontier-ticket` on Row 11; `#close-out-setup` and `#pull-request-sync` on Row 14; Tier 2 actions on Rows 11, 13–14. |
| [preflight.md](references/preflight.md) | `preflight`, `init`, `version`, or a failed `gh`. |

## 3. Route: the first matching row wins

| # | State | Action | Transition |
| :-- | :--- | :--- | :--- |
| 1 | No map and no spec | Chart map (`plan.md`) or publish spec (`plan.md#spec`), per intake. | Route to 2 or 7. |
| 2 | Map is open | Resolve the next decision ticket (`plan.md`), or close the map when none remain. | Tickets remain: route, or **halt** when all are blocked. Map closed: **halt (Boundary 1 exit)**. |
| 3 | Spec is closed, or branch pull request is `MERGED` | Close `<spec>` when open (`gh issue close <spec> --comment "Merged in <pr-url>"`), and report completion. | **Stop.** |
| 4 | No spec | Publish the spec (`plan.md#spec`). | Route to 7. |
| 5 | Spec has `ship-it:changes-requested`, `ticket_set` empty | Remediate the spec (`plan.md#spec-remediation`). | Route to 7. |
| 6 | Spec has `ship-it:changes-requested`, `ticket_set` non-empty | Remediate `ticket_set` (`tickets.md#remediation`). | Route to 9. |
| 7 | Spec lacks `ship-it:validated` | Validate the spec (`verify.md#target-spec`). | Route to 8 (pass), 5 (blockers), or 7 (questions). |
| 8 | `ticket_set` is empty | Slice tickets (`tickets.md`). | Route to 9. |
| 9 | An open `ticket_set` issue lacks `ship-it:validated`, `unprepared_bugs` empty | Run `tickets.md#pre-validation-gate`, then validate `ticket_set` (`verify.md#target-ticket-set`). | `approved`: **halt (Boundary 2 exit)**, or **halt** for open `ship-it:bug` approval. Else route to 6 (blockers) or 9 (questions). |
| 10 | `unprepared_bugs` is non-empty | Prepare the lowest-numbered (`tickets.md#bug-preparation`). | Route to 10 or 9. |
| 11 | An open `ticket_set` issue exists | Work `frontier_ticket` (`implement.md#frontier-ticket`). | Route after each step. |
| 12 | Spec lacks `ship-it:reviewed` | Final review (`verify.md#target-final`, `#shared-rules`). | `approved`: route to 13 or 14. Fix tickets created: route to 9. Else route to 12 after questions. |
| 13 | No pull request for the branch | Close out (`implement.md#initial-close-out`). | **Halt (Boundary 3 exit).** |
| 14 | Pull request is `OPEN` and `unsynced_tickets` is non-empty | Sync the pull request (`implement.md#pull-request-sync`). | **Halt (Boundary 3 exit).** |
| 15 | Pull request is `OPEN` or `CLOSED` | Report that it awaits merge or closed unmerged. | **Stop.** |

- **Two-pass cap**: Rows 5–7, 9, 11 (Steps 3–4), and 12 apply `verify.md#two-pass-cap` before acting.

## 4. Dispatch and verdicts

Run actions per `isolation.md#tier-1-dispatch-packet`. Dispatch one leaf subagent at a time, await its return block, and invalidate `verify.md#comment-cache` on non-`None` `Evidence:`.

- **`failed` or invalid return** (`isolation.md#return-schema`): **Halt**, reporting error, issue, and step.
- **Verification returns**: Run `verify.md#verdict-cross-check`, then `verify.md#question-triage-after-verification`.
- **`Questions` other than `None`** (resolve before remediating Blockers):
  - Below cap or non-verification role: batch-prompt once (interactive tool when available, else plain text and end the turn), post `## Answers` on the target (`<spec>` for slicing, validation, and final review), and invalidate `verify.md#comment-cache`.
  - Fold settled answers by surgical body edit (implementation questions go to the next implementer), strip `ship-it:validated` from edited open tickets and their open direct dependency neighbors, and route.
- **Conductor action or any other return**: Follow the row's Transition.

## 5. Report at every halt

State the boundary and link changed issues by title. End with a question (a reply resumes routing) or one next step:

| Halt | Next step |
| :--- | :--- |
| Boundary 3 exit, or row 15 `OPEN` | `Merge <pr-url> to complete the feature. No further ship-it run is needed.` |
| Row 3, or row 15 `CLOSED` | `Feature complete.` for Row 3, or report that `<pr-url>` closed unmerged. |
| Row 9 with open bug tickets | Review the bug tickets and run `ship-it <slug>`. |
| Row 2 or Row 11 Step 1, all blocked | Break or close the blocker cycle, then run `ship-it <slug>`. |
| Any other halt | `ship-it <slug>` |
