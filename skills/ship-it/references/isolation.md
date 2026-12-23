# Isolation: who runs each action

Isolation keeps authoring bias out of verification while keeping the conductor's context free of raw diffs, transcripts, or implementation rationale.

## Pick the tier

- **Tier 1**: An execution-capable subagent tool (shell and file writes) exists. Disable context inheritance when configurable; pick a subagent that runs `gh` and `git`, not a read-only one.
- **Tier 2**: No execution-capable subagent tool exists, or the harness only forks sessions.

Both tiers keep GitHub issues, comments, labels, and branch commits as the sole state.

## Actions

| Action | Reference | Runs in |
| :--- | :--- | :--- |
| Chart map, resolve grilling ticket | [plan.md](plan.md) | Conductor (needs the user) |
| Draft spec, remediate spec | [plan.md](plan.md#spec) | Conductor (needs the user) |
| Remediate ticket set | [tickets.md#remediation](tickets.md#remediation) | Conductor (needs the user) |
| Resolve research, prototype, or task ticket | [plan.md#ticket-types](plan.md#ticket-types), [plan.md#subagent-execution](plan.md#subagent-execution) | Subagent: `decide` |
| Slice tickets | [tickets.md](tickets.md) | Subagent: `slice` |
| Prepare bug | [tickets.md](tickets.md#bug-preparation) | Subagent: `prepare-bug` |
| Implement ticket | [implement.md](implement.md#implement) | Subagent: `implement` |
| Rework ticket | [implement.md](implement.md#rework) | Subagent: `rework` |
| Validate spec or ticket set | [verify.md](verify.md#target-spec), [verify.md](verify.md#shared-rules) (`Target: spec`); [verify.md](verify.md#target-ticket-set), [verify.md](verify.md#shared-rules), [granularity](tickets.md#granularity-thresholds), [anti-patterns](tickets.md#slicing-anti-patterns) (`Target: ticket-set`) | Subagent: `validate` |
| Review ticket | [verify.md](verify.md#target-ticket), [verify.md](verify.md#shared-rules) (`Target: ticket`) | Subagent: `review` |
| Final review | [verify.md](verify.md#target-final), [verify.md](verify.md#shared-rules) (`Target: final`) | Subagent: `final-review` |
| Close out | [implement.md](implement.md#close-out-setup), [implement.md](implement.md#initial-close-out) | Subagent: `close-out` |
| Sync pull request | [implement.md](implement.md#close-out-setup), [implement.md](implement.md#pull-request-sync) | Subagent: `close-out` |

## Context packets

A packet holds only:

- The artifact under work and its parent (table below).
- The spec's `## Decision Register`, or the map's `## Decisions so far` for `decide`.
- `## Answers` on the target issue, and `## Auto-resolved Decisions` on the spec.
- The repository at the named ref.
- The [Delta-audit directive](#delta-audit-directive) and prior reports when triggered.

A packet never holds conversation history, conductor summaries of intent, prior-phase prose beyond named artifacts, or `## Ship-it State`.
A role reads nothing outside its packet.

| Role | Artifact under work | Parent |
| :--- | :--- | :--- |
| `decide` | Decision ticket | Map |
| `slice` | Tickets it creates | Spec |
| `prepare-bug` | Bug issue | Spec |
| `validate` | Spec, or open tickets | `## Source` request and map, or spec and completed closed tickets |
| `implement`, `rework` | Ticket (`rework`: plus latest `## Review:`) | Spec |
| `review` | Diff from the fixed point, plus `## Handoff` and `## Rework` | Ticket and spec |
| `final-review` | Branch diff from the merge-base | Spec and completed closed tickets |
| `close-out` | Feature branch (and `OPEN` pull request during sync) | Spec and closed tickets |

Roles return missing requirements as Questions, except `slice`, which auto-resolves reversible slice-local defaults (ticket bodies and `## Auto-resolved Decisions`) and escalates scope, observable behavior, or irreversible architecture.

## Tier 1: dispatch packet

Launch a fresh, unforked subagent per [Context packets](#context-packets), forbidding `SKILL.md`, routing queries, or subagents.
Pass only:

- **Role** and **Target** (`spec` | `ticket-set` for `validate`; `ticket` for `review`; `final` for `final-review`).
- **Reference**: The assigned reference file(s) and section anchors, plus [writing.md](writing.md). Treat links to other reference files as citations.
- **Issues**: Target issue number and parent spec or map number.
- **Slug** and **Default branch** (read once via `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`).
- **Base**: For `decide`, `slice`, `prepare-bug`, and `validate`, the SHA of `origin/<default-branch>` from [Session fetch](#session-fetch). Inspect `Base` as-is.
- **Branch**: For every role except `decide` and `slice`.
- **Fetch**: Every role runs no `git fetch` and no remote ref query.
  `decide`, `slice`, `prepare-bug`, and `validate` read `Base` strictly from local refs, returning `failed` naming `Base` (or `origin/<default-branch>` when `Base` is absent) if `Base` does not resolve locally.
  `prepare-bug` also reads `origin/<branch>` from local refs when present, or falls back to detached `Base`.
  `implement`, `rework`, `review`, `final-review`, and `close-out` read `origin/<default-branch>` and `origin/<branch>` from local refs.
  When `origin/<branch>` does not resolve locally, `rework`, `review`, `final-review`, and `close-out` return `failed` naming `origin/<branch>`.
  `implement` treats an unresolved `origin/<branch>` as an absent branch and creates `<branch>` from `origin/<default-branch>`.
  When `origin/<default-branch>` does not resolve locally, `implement` returns `failed` naming `origin/<default-branch>`.
- **Fixed point**: Ticket's starting commit from `## Ship-it State`, for `review` only.
- **Delta audit**: Copy [Delta-audit directive](#delta-audit-directive) verbatim when it applies; omit otherwise.
- **Return block**: The [Return schema](#return-schema) block, with `Verdict:` set to the role's verdicts (never the placeholder) and every other line copied verbatim.

## Session fetch

Before any step, dispatch packet, or `Fixed point` recording reads `origin/<default-branch>` or `origin/<branch>`, advance session fetch coverage monotonically across `none`, `default-branch fetched`, and `default-branch and branch resolved`.
Skip fetching and reuse `Base` once coverage meets or exceeds the mode's target.
A successful fetch advances coverage to that target.
Run each `git fetch` alone per [writing.md](writing.md#shell-conventions), retrying at most once after reading the error.
Then run one standalone `git rev-parse` call to record fetched SHAs, keeping `Base` pinned to the initial `origin/<default-branch>` SHA.

- **Default-branch-only mode** (spec exploration, spec remediation, `decide`, `slice`, and `validate` with `Target: spec`): Target `default-branch fetched`. At `none`, run `git fetch origin +refs/heads/<default-branch>:refs/remotes/origin/<default-branch>`, halting on a second failure.
- **Combined mode** (`validate` with `Target: ticket-set`, `prepare-bug`, `implement`, `rework`, `review`, `final-review`, `close-out`, and `Fixed point` recording): Target `default-branch and branch resolved`. At `none`, run `git fetch origin +refs/heads/<default-branch>:refs/remotes/origin/<default-branch> +refs/heads/<branch>:refs/remotes/origin/<branch>`. At `default-branch fetched`, run `git fetch origin +refs/heads/<branch>:refs/remotes/origin/<branch>` alone without re-fetching `<default-branch>`.
- **Missing remote `<branch>`**: When a combined-mode or follow-up `<branch>` fetch fails because remote `<branch>` is missing (including after one retry), record `<branch>` as absent and advance coverage to `default-branch and branch resolved`. Run the default-branch-only command alone only when coverage was `none`. Halt on any other second failure or fallback failure.

## Delta-audit directive

Copy verbatim into Tier 1 packets, or apply directly in Tier 2, when `Passes` >= 1 (resets included) or `final-review` has an `OPEN` branch pull request:

```text
Delta-audit directive:
1. Read the prior reports for this gate and the control comments (`## Answers` and `## Auto-resolved Decisions`) from GitHub.
2. Verify clearance of every prior Blocker and Question.
3. Restrict new Blockers and `Clarifying Questions` to three classes: uncleared prior findings, defects in text or diffs modified since the prior pass, and factual regressions or contradictions against active code or source requirements.
4. Keep prior Warnings and belated non-regression notes on unchanged surface non-blocking. In validation gates, record those findings as advisory Warnings. In review gates, classify them as Nits or omit them. Suppress verbatim repeated Warnings.
5. Honor all prior settled decisions.
```

## Return schema

Every subagent returns exactly this block:

```text
Verdict: <the role's verdicts>
Issues: #<n>, ...
Questions: <numbered list, or None>
Evidence: <link to the issue comment holding the full report, or None>
```

Verdicts: `validate`, `review`, and `final-review` return `approved | changes-requested | questions | failed`. Every other role returns `done | questions | failed`.
Actions posting no report return `Evidence: None`.
The conductor reads only this block.

## Tier 2

Run actions in the current session, except validation or review may run only as the session's first action.
When the next routing row is validation or review after another action, halt and print `ship-it <slug>` for a fresh session.
Apply [Session fetch](#session-fetch) and the `Fetch` field rules from [Tier 1](#tier-1-dispatch-packet) to every role.

Apply [Delta-audit directive](#delta-audit-directive) directly on first-action verification when the directive applies, and read `review`'s fixed point from `## Ship-it State`.
