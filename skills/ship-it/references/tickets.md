# Tickets: split a spec into session-sized slices

Break a validated spec into vertical tracer-bullet tickets that serve as the low-level design.
Each ticket gives its slice exact touchpoints and design deltas, and every feature produces at least one.

## Process

### 1. Read the spec and explore the codebase

Read the validated spec body without comment queries, including `## Decision Register` and `## Deferred to slicing`.
Per the [`Fetch` field](isolation.md#tier-1-dispatch-packet), run no `git fetch` or remote ref query and read `Base` (the SHA of `origin/<default-branch>`) strictly from local refs. Return `failed` naming `Base` (or `origin/<default-branch>` when `Base` is absent) if `Base` does not resolve locally. Inspect `Base` with read-only git commands on explicit paths, leaving local branches and dirty trees untouched.
Search for the files, symbols, types, and test suites each slice touches, anchored on the spec's modules and contracts, and look for prefactoring that simplifies later slices.
When a slice covers an enumerable source set, enumerate every member from the spec and active code.

### 2. Draft vertical slices

- Cut each slice as a narrow, complete path through every touched layer per [Slicing anti-patterns](#slicing-anti-patterns).
- Author each slice with the [Ticket template](#ticket-template), honoring `## Decision Register` entries.
- Cover every `## Deferred to slicing` entry across the ticket set.
- Emit `## Consolidation checklist` when `## Acceptance criteria` quantify over an enumerable source set (`every`, `all`, or `each`) without naming every member. List every member. Omit it on other tickets and on `ship-it:bug` tickets.
- Auto-resolve reversible slice-local defaults supported by active code or the spec, and record each for `## Auto-resolved Decisions`.
- Batch any irreversible scope, product-behaviour, or architecture Question and return `questions` with `Evidence: None` before creating any ticket.
- Put verification in every slice: organize tests by domain seam or state direct checks per [Universal Testing Standards](writing.md#universal-testing-standards).
- For mechanical refactors across the codebase, use expand → migrate → contract.

### 3. Publish in dependency order

Publish blockers first so dependants can cite their numbers.
Create each issue with `gh issue create --title "[<slug>] Ticket: <gist>" --body-file <file> --label "ship-it:ticket"`, linking per [Relationships](#relationships).

When defaults were auto-resolved, post one comment on `<spec>` with this format:

```markdown
## Auto-resolved Decisions
- **#<ticket>** [<section>]: <chosen reversible default> (<spec or active-code anchor>; reversible: <scope>)
```

Return `done` with `Issues:` listing all created tickets (`#<n>, ...`) and `Evidence:` set to the `## Auto-resolved Decisions` comment URL or `None`.

## Granularity thresholds

- **Lower bound**: Each ticket changes executable behaviour verified by tests or direct checks. Collapse work without a testable consumer seam.
- **Upper bound**: Keep each ticket inside one fresh context window and one coherent domain.
- **Precedence**: Slicing anti-patterns outrank size-driven splits. Split only when the upper bound breaks and every resulting slice keeps a testable vertical seam.
- **Small specs**: Default a compact, localized spec to one ticket.
- **Prefactoring**: Give it a ticket, sequenced first, only when two or more later tickets use it.

## Slicing anti-patterns

- **Docs-Tail**: A trailing ticket only for documentation. Bundle docs into the functional ticket so docs never ship stale, omitted, or apart from behaviour.
- **Config-Preamble**: A first ticket declaring unused settings or dependencies. Fold config into the first consumer so dead defaults and unused config never ship.
- **Horizontal Slice**: Separate tickets for data, logic, and interface. Cut vertically through all layers so unintegrated layers never block verification.
- **Orphaned Scaffolding**: Empty modules or stubs as a ticket. Create scaffolding in the ticket that wires real callers so dead placeholders and untested seams never ship.
- **Micro-Refactor**: A rename or cleanup ticket blocking functional work. Absorb cleanup into the touched ticket to avoid review churn without a user-visible seam.

## Ticket template

Tickets own the low-level design. Cite `Spec § <section>` for every spec-owned contract and never restate it.
Write `Not applicable, because <reason>.` in any section without content.

```markdown
## Slice goal

Name the vertical slice in one to two sentences and cite the `Spec § <section>` it implements.

## Low-level design

- **Touchpoints**: Name the exact files, modules, and symbols to create, modify, or remove.
- **Design deltas**: Specify slice-local symbol signatures, step order, state flow, failure handling, and boundaries with sibling tickets (what the slice introduces, leaves, or removes). Never write bare pointer stubs.

## Acceptance criteria

- [ ] <Self-contained, single-sentence imperative check, including edge cases and negative invariants>

<!-- Only when criteria quantify over an enumerable set without naming every member: -->
## Consolidation checklist

- [ ] <member>
```

Keep `## Acceptance criteria` self-contained, even where that repeats the spec. Omit line numbers and literal code blocks, and name exact paths, modules, and symbols.

## Relationships

Native GitHub links hold all relationships:

- **Write on creation**: Run `gh issue create` with `--parent <spec-id>` and `--blocked-by <blocker-ids>` (comma-separated). Read back `gh issue view <n> --json parent,blockedBy`, and add each absent link with `gh issue edit <n> --parent <spec-id> --add-blocked-by <blocker-id>`. Never ignore a failed write.
- **Read on inspection**: A ticket's blockers are its `blockedBy` numbers, and its dependants are the open tickets whose `blockedBy` names it. Its open direct dependency neighbors are its open blockers and dependants. Evaluate open tickets in ascending number order against the snapshot's closed-ticket set, and stop at the first ticket whose blockers all have `state: "CLOSED"`.

## Remediation

When ticket-set validation applies `ship-it:changes-requested` to `<spec>`:

1. **Read**: Read the latest `## Validation: Ticket set` report, `## Answers`, and `## Auto-resolved Decisions` on `<spec>` via [verify.md](verify.md#comment-cache), and fetch open tickets once per [writing.md](writing.md#bounded-search-truncation).
2. **Edit**: Fold settled `## Answers` into open ticket bodies and resolve Blockers with surgical body edits. Leave advisory Warnings untouched, because editing them strips `ship-it:validated` and widens revalidation.
   - Post no ticket comments and no `## Answers`. Post one `## Auto-resolved Decisions` comment on `<spec>` for each reversible slice-local default, invalidating `<spec>` per [verify.md](verify.md#comment-cache).
   - On bug tickets, fix the root cause, reproduction seam, or criteria. On feature tickets, fix the low-level design, add missing slices, and close redundant tickets (`gh issue close <n> --reason "not planned"`).
   - Obtain user approval when a change alters scope.
   - **Consistency sweep**: When an edit changes a term, threshold, symbol home, or shared contract, update every open ticket body in the same pass.
   - **Checklists**: Preserve `## Consolidation checklist` items and their `- [x]` states. On feature tickets lacking `ship-it:reviewed` and `ship-it:changes-requested`, reset `- [x]` items to `- [ ]` unless a prior `## Review: Ticket` report exists. Add new members unchecked.
3. **Labels**: Strip `ship-it:validated` only from edited, created, or split tickets and their open direct dependency neighbors. Keep `ship-it:validated` on untouched tickets.
4. **Clear**: Remove `ship-it:changes-requested` from `<spec>`.
5. **Continue**: Refresh touched issues and route per `SKILL.md` § 2–3.

## Pre-validation gate

The conductor runs this inside Row 9 before dispatching `validate` (`Target: ticket-set`), on every path into Row 9.

1. **Read**: Run `gh issue list --search "[<slug>] in:title" --state open --limit 100 --json number,title,body,labels,parent,blockedBy`, checking truncation per [writing.md](writing.md#bounded-search-truncation). Re-read each issue returned or edited by the preceding action (`prior_touched`) via `gh issue view <n> --json number,title,body,labels,assignees,state,stateReason,parent,blockedBy`.
2. **Filter**: Keep open issues whose title starts with `[<slug>]` or whose number is in `prior_touched`. Exclude `ship-it:spec`, `ship-it:map`, decision-ticket labels (`ship-it:research`, `ship-it:prototype`, `ship-it:grilling`, `ship-it:task`), and `ship-it:bug` lacking `ship-it:ticket`.
3. **Repair directly** (no subagent; temporary `--body-file` payloads, deleted immediately):
   - A missing or malformed `[<slug>] ` title prefix (`gh issue edit <n> --title ...`).
   - A missing `ship-it:ticket` label (`gh issue edit <n> --add-label "ship-it:ticket"`).
   - A missing parent link (`gh issue edit <n> --parent <spec>`).
   - A legacy ticket (with `Part of #<spec>` or `## Blocked by` in its body): add each native link, then delete those body lines. This is the only body-text relationship read.
4. **Invalidate and halt**: Strip `ship-it:validated` from gate-edited tickets and their open direct dependency neighbors ([Relationships](#relationships)), refreshing them in the snapshot (`SKILL.md` § 2). Halt and ask the user when the open blocker graph holds a multi-ticket semantic cycle.

## Bug preparation

Diagnose an open `ship-it:bug` issue lacking `ship-it:ticket`, define a reproduction seam, and format the issue as a bug ticket.
File bug issues as `[<slug>] <gist>` with `ship-it:bug`.

1. **Investigate**: Read the bug issue, its parent spec, and its `## Answers`. Per the [`Fetch` field](isolation.md#tier-1-dispatch-packet), run no `git fetch` or remote ref query and read `Base` and `<branch>` strictly from local refs. Return `failed` naming `Base` (or `origin/<default-branch>` when `Base` is absent) if `Base` does not resolve locally. Check out `<branch>` when `<branch>` resolves locally, or `Base` when `<branch>` does not exist, and locate the defect by targeted search. When an unwritten product fact blocks diagnosis, post the questions on the bug issue and return `questions` without adding `ship-it:ticket`.
2. **Reproduce**: Find or verify a targeted test or CLI command that fails reliably before any fix. Discard temporary edits afterward.
3. **Persist**: Write the body with the template below, run `gh issue edit <n> --body-file <file> --parent <spec-id> --add-label "ship-it:ticket"`, and keep `ship-it:bug` as provenance.
4. **Return**: `done` with `Evidence: None`.

```markdown
## Root cause

<mechanism>

## Reproduction seam

<test or CLI command failing before fix>

## Acceptance criteria

- [ ] <Self-contained, single-sentence imperative check>
```
