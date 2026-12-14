# Verify: audit a spec, ticket set, ticket, or feature branch

## Shared rules

- **Read-only**: Never edit the artifact under audit, except named checklist toggles.
- **Zero assumption**: Record a Question when an omitted requirement fact blocks judgment. Never infer intent or assume edge-case safety.
- **Command-backed Blockers**: Before raising a Blocker on a repository or environment fact, run a read-only command this pass and cite its output.
- **Base ref**: Per the [`Fetch` field](isolation.md#tier-1-dispatch-packet), run no `git fetch` or remote ref query and read `Base` strictly from local refs. Return `failed` naming `Base` (or `origin/<default-branch>` when `Base` is absent) if `Base` does not resolve locally.
- **Pass 1 is complete**: Map every spec behaviour, Decision Register entry, and Deferred entry to the artifact.
- **Delta-only when directed**: Under the [delta-audit directive](isolation.md#delta-audit-directive), raise nothing outside its scope.
- **Altitude**: `Target: spec` forbids low-level detail (file paths, internal functions, and slice flags outside `## Decision Register`; public contracts and `Reproduction seam` commands are exempt). Altitude violations on either target are Blockers, including missing `Target: ticket-set` detail (absent exact touchpoints, pointer-only `Design deltas`, or non-self-contained criteria). `Not applicable, because <reason>.` counts as content.
- **Prose**: Local guides override [Core Rules](writing.md#core-rules). Other breaches are validation Warnings and review Nits. Ambiguity, contradictions, [Universal Testing Standards](writing.md#universal-testing-standards), [shell conventions](writing.md#shell-conventions), and [bounded-search truncation](writing.md#bounded-search-truncation) are Blockers.
- **Reports**: Render populated subsections only, formatting each as `**<B|W|Q|S|D>-<n>** [<anchor>]: <text>`. Post the report and return its URL in `Evidence:` ([isolation.md](isolation.md#return-schema)). Clean pass-1 validation posts nothing (`Evidence: None`). Clean pass 2+ posts only `## Validation: <Spec|Ticket set>` and `**Verdict**: Validated`.

### Severity and outcomes

| Severity | Test | Effect |
| :--- | :--- | :--- |
| **Blocker** | Wrong, incomplete, unverified, or contradicts requirements, settled decisions, invariants, or active code. | Verdict `changes-requested` (plus Questions). Add `ship-it:changes-requested` to `<spec>` or the ticket. |
| **Question** | Needed fact is unwritten with no unambiguous code or spec default. | Verdict `questions` when no Blocker. No label. |
| **Warning** | Non-overridden Core Rules breach, harmless repetition, unambiguous inherited default (name default and anchor), or belated note on unchanged surface. Validation only. | Advisory. |
| **Nit** | Non-overridden Core Rules breach, typo, or naming fix on a correct diff. Review only. | Report only. |

Warnings, Nits, or nothing yield verdict `approved`, adding `ship-it:validated` (validation) or `ship-it:reviewed` (review).
On `Target: ticket-set`, add `ship-it:validated` to open tickets lacking Blockers or Questions, strip it from cited tickets, and add `ship-it:changes-requested` to `<spec>`.
The conductor closes reviewed tickets.

## Target: spec

- **Checks**: Check contradictions with requirements, settled decisions, invariants, or active code on `origin/<default-branch>` at `Base`, plus boundaries, contracts, repository instruction files, ADRs, source fidelity, traceability, test seams, and altitude.
- **Spec altitude**: Raise Blockers and Questions only where two implementers could disagree on a cross-component boundary, contract, or invariant. Exempt `## Deferred to slicing` unless an entry contradicts requirements, settled decisions, invariants, or code.
- **Unimplemented requirements**: Treat them as work to build. Raise a Blocker only when the spec misstates existing code.
- **Pass 2+**: Limit the edit surface to sections cited in the latest report and later `## Answers`.
- **Report**: `## Validation: Spec`, `**Verdict**: Validated | Changes requested | Questions pending`, then `### Blockers`, `### Warnings`, and `### Clarifying Questions` on `<spec>`.

## Target: ticket-set

- **Checks**:
  - Contradictions, named files, symbols, and callers against active code on `<branch>` (when `<branch>` or `origin/<branch>` resolves locally) or `origin/<default-branch>` at `Base`.
  - Design completeness: concrete `Touchpoints`, actionable `Design deltas` with sibling-ticket boundaries, and caller edge cases.
  - Altitude: cite each spec-owned contract by `Spec §` without restating it.
  - Traceability: pass 1 maps every spec behaviour, Decision Register entry, and Deferred entry to an open or `COMPLETED` ticket and flags unrequested work.
  - Slicing: check [Granularity](tickets.md#granularity-thresholds) and [Slicing anti-patterns](tickets.md#slicing-anti-patterns) (anti-patterns are Blockers).
  - Bug tickets follow the [bug template](tickets.md#bug-preparation) and skip design and slicing checks.
  - Consolidation checklists: required on feature tickets quantifying over an unnamed enumerable set, and forbidden on bug tickets. A pre-checked `- [x]` item is a Blocker unless `ship-it:reviewed`, `ship-it:changes-requested`, or a prior `## Review: Ticket` report exists.
- **Pass 2+**: Deep-audit only unvalidated open tickets and their open direct dependency neighbors ([Relationships](tickets.md#relationships)), downgrading belated notes on untouched `ship-it:validated` tickets to Warnings.
- **Report**: `## Validation: Ticket set` (spec format) on `<spec>`, tagging each bullet `[#<n>, ...]` with affected open tickets.

## Target: ticket

Audit one ticket's diff. Return `failed` when the packet's fixed point is missing or unresolvable, or when `<fixed-point>...HEAD` is empty.

1. Read `origin/<branch>` from local refs per the [`Fetch` field](isolation.md#tier-1-dispatch-packet), check out `<branch>`, and survey `git --no-pager diff --stat <fixed-point>...HEAD` (inspecting the [delta range](#diff-axes) on pass 2+).
2. Check verification evidence in `## Handoff` and `## Rework`. Missing evidence is a Blocker.
3. Run [diff axes](#diff-axes), touched-module suites, named edge cases, and external caller sweeps when a signature or shared contract changes.
4. Verify all `- [ ]` items and any `- [x]` regressions in `## Consolidation checklist` (failures are `### Spec` Blockers), and never approve with unchecked items. Toggle verified items once (`gh issue edit <n> --body-file <file>`).
5. Post `## Review: Ticket #<n>` on the ticket, even on a clean pass 1.

## Target: final

Audit the feature diff after every ticket closes. The fixed point is `git merge-base origin/<default-branch> HEAD`. Read no comments on closed tickets. Return `failed` if the merge-base fails or the diff is empty.

1. Read `origin/<default-branch>` and `origin/<branch>` from local refs per the [`Fetch` field](isolation.md#tier-1-dispatch-packet), check out `<branch>`, and survey `git --no-pager diff --stat <merge-base>...HEAD`. Inspect `<merge-base>..HEAD` on full runs, or the [delta range](#diff-axes) on delta-audit runs.
2. Run the spec's `## Testing seams` and closed tickets' criteria (missing verification is a Blocker). On delta-audit runs, re-run only changed checks, prior failures, and criteria of tickets closed since the latest `## Review: Final` report (all closed tickets when none exists).
3. Run [diff axes](#diff-axes), checking across tickets for every observable behaviour and Decision Register entry without dead code or naming drift. On delta-audit runs, also verify newly closed tickets, raising only uncleared prior findings, defects in the delta or those tickets, and cross-ticket regressions per the [delta-audit directive](isolation.md#delta-audit-directive).
4. Post `## Review: Final` on `<spec>` with `**Audited**:` spanning the full `<merge-base>..<head-sha>`, adding `ship-it:reviewed` to `<spec>` when approved.
5. On Blockers, create `[<slug>] Ticket: Fix <gist>` (`ship-it:ticket`, `--parent <spec-id>`) covering every Blocker and list each in `Issues:`, using [ticket template](tickets.md#ticket-template) (`## Slice goal` quotes the Blocker and cites `Spec §`, and settled guidance enters criteria).

### Diff axes

- **Delta range**: On delta-audit runs, inspect `<prev-head-sha>..HEAD` from the latest `**Audited**:` line (or `## Rework` commits on `Target: ticket`), or `<fixed-point>..HEAD` when absent. When `HEAD` is unchanged, check folded edits against `<fixed-point>..HEAD`.
- **Standards**: Read `CONTRIBUTING.md`, style guides, and linter config (skip issues linters catch), and enforce [Universal Testing Standards](writing.md#universal-testing-standards) (violations are Blockers).
- **Spec**: Audit against the spec design and ticket `## Low-level design` and `## Acceptance criteria` (bugs: `## Root cause`, `## Reproduction seam`, `## Acceptance criteria`). Quote the requirement for each divergence.

Review report format: `## Review: <Ticket #n | Final>`, `**Verdict**: Approved | Changes requested | Questions pending`, ``**Audited**: `<fixed-point>..<head-sha>` (<diff stat>; <verification summary>)``, `### Standards` (S-n, `[<file#Lx>]`), `### Spec` (D-n, `[<spec § heading>]`), and `### Clarifying Questions` (Q-n). Clean passes keep the first three lines. `**Audited**:` always spans `<fixed-point>..<head-sha>`.

## Gate control

Run by the conductor only on gate rows. Verification roles skip Gate control.

### Comment cache

Cache `<n>`'s comments in `SKILL.md` § 2's snapshot, discarded at every halt, turn end, `#cap-halt` re-query, or `Conflict`:

- **Lookup**: On a miss, run `gh issue view <n> --json comments --jq '[.comments[] | {url, body}]'`, serving `## Ship-it State` (`last` on `<spec>`), `## Answers`, `## Auto-resolved Decisions`, and the latest `## Validation:` or `## Review:` report.
- **Updates**: Update `## Ship-it State` `{url, body}` in place on create (`gh issue comment` URL) or `PATCH`. Invalidate `<n>`'s non-State cache when `Evidence:` targets `<n>` or the conductor posts `## Answers` or `## Auto-resolved Decisions` on `<n>`, preserving `## Ship-it State`.

### Ship-it State

Only the conductor writes `## Ship-it State` (one comment on `<spec>`). No routing, count, handoff, cross-check, fixed-point, or state check reads reports.

- **Lookup**: Read the `last` `## Ship-it State` `{url, body}` on `<spec>` via [Comment cache](#comment-cache), reading the whole body.
- **Contents**: Two tables starting at 0: gate rows `spec-validation`, `ticket-set-validation`, and `final-review` (`Passes`, `Non-approved`), and ticket rows `#<n>` (`Fixed point`, `Handed off` as `yes` or `no`, `Passes`, `Non-approved`).
- **Writes**: Create via `gh issue comment` (save URL), edit via `gh api -X PATCH "repos/{owner}/{repo}/issues/comments/<id>" -F body=@<file>` (`<id>` ends `url`), delete the temp file, and update [Comment cache](#comment-cache) in place. Update only when:
  - **Verdict passes cross-check**: Increment `Passes` by 1, and add 1 to `Non-approved` on `changes-requested` or `questions`. `approved` zeroes both counts for that gate, starting the next cycle at pass 1.
  - **Ticket handed off**: Before `implement` lacking `Fixed point`, record the SHA from `git rev-parse origin/<branch>` (or `git rev-parse origin/<default-branch>` when absent), and set `Handed off` to `yes` on `implement` `done`.
  - **Human gate reset** (cap halt choice 1): Set `Non-approved` to 0 while keeping `Passes` so later passes stay delta-only.
- **Missing comment**: Create with zero counts and report at the next halt. Halt and ask if a ticket under review lacks `Fixed point`.
- **Labels win**: A gate carrying its approval label is closed regardless of counts.

### Two-pass cap

Pass 1 is a full audit unless `final-review` runs with an `OPEN` branch pull request. That run and pass 2+ carry the delta-audit directive.
Rows 5–7, 9, 11 (Steps 3–4), and 12 check `Non-approved` first. When `Non-approved` reaches 2, run `#cap-halt` (both `changes-requested` and `questions` count).

Before verification dispatch, read `Passes` and pass the [delta audit](isolation.md#delta-audit-directive) and fixed point per [Tier 1](isolation.md#tier-1-dispatch-packet) or [Tier 2](isolation.md#tier-2). Omit both on non-verification roles.

### Cap halt

Name the gate and issue, link the latest report ([Comment cache](#comment-cache)), list unresolved findings and `Questions`, and offer exactly three choices (interactive tool when available, else plain text before ending the turn):

1. **Reply with guidance**: Post `## Answers` on the gate issue, fold into target bodies (spec, open tickets, ticket and spec on contract changes, or open fix-ticket criteria) and strip `ship-it:validated` from edited open tickets and their open direct dependency neighbors, then re-query and route.
2. **Apply approval label manually**: Waiver only (`ship-it:validated` on `<spec>` or all open `ticket_set` tickets; `ship-it:reviewed` on `<n>` or `<spec>`). Re-query and route once applied.
3. **Stop**: End the run without changing labels.

### Verdict cross-check

Run before question triage or routing on every non-`failed` `validate`, `review`, or `final-review` return.

1. **Fetch** `gh issue view <issue> --json labels --jq '[.labels[].name]'` on the Verdict issue (`<n>` for review, `<spec>` else).
2. **Return fields**: Reject `approved` when `Questions:` is not `None`, and reject verdicts outside the role's set ([isolation.md](isolation.md#return-schema)), such as `done`, as invalid (`invalid verdict <v> for <role>`), halting before step 3.
3. **Labels**: The approval label (`approval`) is `ship-it:validated` (spec, ticket-set) or `ship-it:reviewed` (ticket, final). Standard gates require `approval` without `ship-it:changes-requested` on `approved`, `ship-it:changes-requested` without `approval` on `changes-requested`, and neither on `questions`. Exceptions:
   - **Ticket-set**: `changes-requested` requires `ship-it:changes-requested` on `<spec>`. On `approved` or `questions`, run `gh api --paginate "repos/{owner}/{repo}/issues?state=open&labels=ship-it:ticket&per_page=100" --jq '.[] | select(.pull_request == null and (.title | startswith("[<slug>]"))) | {number, labels: [.labels[].name]}'` (bypassing search lag): every open `ticket_set` ticket must appear, `<spec>` lacks `ship-it:changes-requested`, and `ship-it:validated` is present on `<spec>` in both cases, and on all listed tickets (`approved`) or absent from at least one listed ticket (`questions`). Refresh `<spec>` and open `ticket_set` labels in the snapshot from step 1 and this query. On `changes-requested`, run this query after step 4 passes, and trigger `SKILL.md` § 2 **Conflict** if an open ticket is missing.
   - **Final `changes-requested`**: `<spec>` lacks `ship-it:reviewed`, `Issues:` names a new ticket absent from pre-dispatch `ticket_set`, and `gh issue view <fix> --json state,labels,title` shows `OPEN`, `ship-it:ticket`, no `ship-it:validated`, and the `[<slug>]` prefix.
4. **Mismatch halt**: Route auth or network `gh` errors to `SKILL.md` § 2 `Errors`. On any failed check (including unresolved fix-ticket IDs), halt as `failed` reporting expected versus observed verdict, labels, issue, and step. When all pass, update `## Ship-it State`.

### Question triage after verification

- **Cap reached**: When the verdict brings `Non-approved` to 2, run `#cap-halt` with the remaining questions instead of prompting for `## Answers`.
