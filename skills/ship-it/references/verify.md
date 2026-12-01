# Verify: audit a spec, ticket set, ticket, or feature branch

## Shared rules

- **Read-only**: Never edit the artifact under audit, except the checklist toggles named below.
- **Zero assumption**: Record a Question when judging needs an omitted requirement fact; never infer intent or assume edge-case safety.
- **Command-backed Blockers**: Before raising a Blocker on a repository or environment fact, run a read-only command this pass and cite its output.
- **Pass 1 is complete**: Map every spec behaviour, Decision Register entry, and Deferred entry to the artifact.
- **Delta-only when directed**: Under the [delta-audit directive](isolation.md#delta-audit-directive), raise nothing outside its scope.
- **Altitude**: `Target: spec` forbids low-level detail (file paths, internal functions, slice flags outside `## Decision Register`; public contracts and `Reproduction seam` commands exempt). Altitude breaches on either target are Blockers, including missing low-level detail in `Target: ticket-set` (no exact touchpoints, pointer-only `Design deltas`, non-self-contained criteria). `Not applicable, because <reason>.` is valid content.
- **Prose**: Local style guides override [Core Rules](writing.md#core-rules); other breaches are validation Warnings and review Nits. Ambiguity, contradictions, [Universal Testing Standards](writing.md#universal-testing-standards), [shell conventions](writing.md#shell-conventions), and [bounded-search truncation](writing.md#bounded-search-truncation) are Blockers.
- **Reports**: Render populated subsections only, each finding `**<B|W|Q|S|D>-<n>** [<anchor>]: <text>`, post report, and return URL in `Evidence:` ([isolation.md](isolation.md#return-schema)). Clean pass-1 validation posts nothing (`Evidence: None`); clean pass 2+ posts only `## Validation: <Spec|Ticket set>` and `**Verdict**: Validated`.

### Severity and outcomes

| Severity | Test | Effect |
| :--- | :--- | :--- |
| **Blocker** | Wrong, incomplete, unverified, or contradicts requirements, settled decisions, invariants, or active code. | `changes-requested` (plus Questions); add `ship-it:changes-requested` to `<spec>` or reviewed ticket. |
| **Question** | Needed fact is unwritten with no unambiguous code or spec default. | `questions` when no Blocker; no label. |
| **Warning** | Non-overridden Core Rules breach, harmless repetition, unambiguous inherited default (name default and anchor), or belated note on unchanged surface (validation only). | Advisory. |
| **Nit** | Non-overridden Core Rules breach, typo, or naming fix on a correct diff. Review only. | Report only. |

Warnings, Nits, or nothing: `approved`, adding `ship-it:validated` (validation) or `ship-it:reviewed` (review).
`Target: ticket-set`: add `ship-it:validated` to open tickets without Blockers or Questions, remove `ship-it:validated` from cited tickets, and add `ship-it:changes-requested` to `<spec>`.
The conductor closes reviewed tickets.

## Target: spec

- **Checks**: Contradictions with requirements, settled decisions, invariants, or active code on `origin/<default-branch>` at `Base` (fetch only if `Base` is absent or unresolvable locally; fall back to local `HEAD` with one Warning if fetch fails). Check boundaries and contracts against active code, repo instruction files, and ADRs, plus source fidelity, traceability, test seams, and altitude.
- **Spec altitude**: Raise Blockers and Questions only where two implementers could disagree on a cross-component boundary, contract, or invariant; exempt `## Deferred to slicing` unless contradicting requirements, settled decisions, invariants, or code.
- **Unimplemented requirements**: Treat as work to build; raise a Blocker only when the spec misstates existing code.
- **Pass 2+**: Limit the edit surface to sections cited in the latest report and later `## Answers`.
- **Report**: `## Validation: Spec`, `**Verdict**: Validated | Changes requested | Questions pending`, then `### Blockers`, `### Warnings`, `### Clarifying Questions`, on `<spec>`.

## Target: ticket-set

- **Checks**:
  - Contradictions, and every named file, symbol, and caller against active code on `<branch>` (when `<branch>` or `origin/<branch>` resolves locally) or `origin/<default-branch>` at `Base` (fetch only if `Base` is absent or unresolvable locally; fall back to local `HEAD` with one Warning if fetch fails).
  - Design completeness: concrete `Touchpoints`, actionable `Design deltas` with sibling-ticket boundaries, and caller edge cases.
  - Altitude: cite each spec-owned contract by `Spec §`, never restating it.
  - Traceability: pass 1 maps every spec behaviour, Decision Register entry, and Deferred entry to an open or `COMPLETED` ticket and flags unrequested work.
  - Slicing against [Granularity](tickets.md#granularity-thresholds) and [Slicing anti-patterns](tickets.md#slicing-anti-patterns), anti-patterns being Blockers.
  - Bug tickets follow the [bug template](tickets.md#bug-preparation) and skip design and slicing checks.
  - Consolidation checklists: required on feature tickets whose criteria quantify over an unnamed enumerable set, forbidden on bugs. Pre-checked `- [x]` items are Blockers only when no `ship-it:reviewed`, `ship-it:changes-requested`, or prior `## Review: Ticket` report exists.
- **Pass 2+**: Deep-audit only unvalidated open tickets and open direct dependency neighbors ([Relationships](tickets.md#relationships)); downgrade belated notes on untouched `ship-it:validated` tickets to Warnings.
- **Report**: `## Validation: Ticket set` in spec format on `<spec>`, tagging each bullet `[#<n>, ...]` with affected open tickets.

## Target: ticket

Audit one ticket's diff. Return `failed` when the packet's fixed point is missing or unresolvable, or `<fixed-point>...HEAD` is empty.

1. Fetch and check out `<branch>`, surveying `git --no-pager diff --stat <fixed-point>...HEAD`. On pass 2+, inspect `<prev-head-sha>..HEAD` (latest `**Audited**:`) or `## Rework` commits, else `<fixed-point>..HEAD` (if `HEAD` is unchanged, check folded edits against `<fixed-point>..HEAD`).
2. Check `## Handoff` and `## Rework` verification evidence; missing evidence is a Blocker.
3. Run [diff axes](#diff-axes), touched-module suites, named edge cases, and external caller sweeps on signature or shared-contract changes.
4. Verify every `- [ ]` item and `- [x]` regression in `## Consolidation checklist` (failures are `### Spec` Blockers); never approve with unchecked items. Toggle verified items once via `gh issue edit <n> --body-file <file>`.
5. Post `## Review: Ticket #<n>` on the ticket, even on a clean pass 1.

## Target: final

Audit the feature diff once all tickets close; fixed point is `git merge-base origin/<default-branch> HEAD`. Read no closed-ticket comments. Return `failed` when merge-base does not resolve or the diff is empty.

1. Fetch `origin/<default-branch>` and `<branch>`, check out `<branch>`, and survey `git --no-pager diff --stat <merge-base>...HEAD`. Inspect `<merge-base>..HEAD` on full runs, or `<prev-head-sha>..HEAD` from latest `## Review: Final` `**Audited**:` on delta-audit runs (else `<merge-base>..HEAD` if absent); if `HEAD` is unchanged, check folded edits against `<merge-base>..HEAD`.
2. Run spec `## Testing seams` and closed tickets' criteria (missing verification is a Blocker). On delta-audit runs, re-run only changed checks, prior failures, and criteria of tickets closed since latest `## Review: Final` (all closed tickets if none exists).
3. Run [diff axes](#diff-axes), checking every observable behaviour and Decision Register entry across tickets for dead code or inconsistent names. On delta-audit runs, also verify newly closed tickets, raising only uncleared prior findings, delta or ticket defects, and cross-ticket regressions.
4. Post `## Review: Final` on `<spec>` with `**Audited**:` spanning the full `<merge-base>..<head-sha>` range, adding `ship-it:reviewed` on `<spec>` when approved.
5. On Blockers, create `[<slug>] Ticket: Fix <gist>` tickets (`ship-it:ticket`, `--parent <spec-id>`) covering every Blocker and list in `Issues:`. Follow [ticket template](tickets.md#ticket-template): `## Slice goal` quotes the Blocker and cites `Spec §`; settled guidance enters criteria.
### Diff axes

- **Standards**: Read `CONTRIBUTING.md`, style guides, and linter config (skip linter-caught issues). Flag ticket-numbered files, ad-hoc harnesses, and transient references as [Universal Testing Standards](writing.md#universal-testing-standards) Blockers.
- **Spec**: Audit against cross-cutting spec design and ticket `## Low-level design` + `## Acceptance criteria` (bugs: `## Root cause`, `## Reproduction seam`, `## Acceptance criteria`). Quote requirement per divergence.

Review report: `## Review: <Ticket #n | Final>`, `**Verdict**: Approved | Changes requested | Questions pending`, ``**Audited**: `<fixed-point>..<head-sha>` (<diff stat>; <verification summary>)``, then `### Standards` (S-n, `[<file#Lx>]`), `### Spec` (D-n, `[<spec § heading>]`), `### Clarifying Questions` (Q-n). Clean passes keep only the first three lines; `**Audited**:` always spans full range.

## Gate control

Conductor only on gate rows; verification roles skip Gate control.

### Ship-it State

Only the conductor writes `## Ship-it State` (one comment on `<spec>`). No routing, count, handoff, cross-check, fixed-point, or state decision reads reports.

- **Lookup**: `gh issue view <spec> --json comments --jq '[.comments[] | select(.body | startswith("## Ship-it State")) | {url, body}] | last'`. Read the whole body.
- **Contents**: Two tables—gate rows `spec-validation`, `ticket-set-validation`, `final-review` (`Passes`, `Non-approved`), and ticket rows per `#<n>` (`Fixed point`, `Handed off` (`yes`|`no`), `Passes`, `Non-approved`)—starting at 0.
- **Writes**: Create via `gh issue comment`, edit via `gh api -X PATCH repos/{owner}/{repo}/issues/comments/<id> -F body=@<file>` (`<id>` ends `url`), deleting temp file. Update only when:
  - **Verdict passes cross-check**: `Passes` + 1; `changes-requested`/`questions` adds 1 to `Non-approved`. `approved` zeroes both per gate, starting next cycle at pass 1.
  - **Ticket handed off**: Before `implement` lacking `Fixed point`, record sha from `git ls-remote origin refs/heads/<branch>` (else `git rev-parse origin/<default-branch>`). Set `Handed off` to `yes` on `implement` `done`.
  - **Human gate reset** (cap halt choice 1): `Non-approved` becomes 0; `Passes` stays so later passes stay delta-only.
- **Missing comment**: Create with zero counts and report at next halt. A ticket under review lacking `Fixed point` halts and asks.
- **Labels win**: A gate carrying its approval label is closed regardless of counts.

### Two-pass cap

Pass 1 is a full audit unless `final-review` runs with an `OPEN` branch pull request; that run and pass 2+ carry the delta-audit directive.
Rows 5–7, 9, 11 (Steps 3–4), and 12 check `Non-approved` first; at 2, run the cap halt (`changes-requested` and `questions` both count).

Before verification dispatch, read `Passes` and pass [delta audit](isolation.md#delta-audit-directive) and fixed point per [Tier 1](isolation.md#tier-1-dispatch-packet) and [Tier 2](isolation.md#tier-2) (omit on non-verification roles).

### Cap halt

Name the gate and issue, link the latest report, list unresolved findings and `Questions`, and offer exactly three choices (interactive tool if available, else plain text before turn end):

1. **Reply with guidance**: Post `## Answers` on gate issue, fold into target bodies (spec, open tickets, ticket and spec on contract changes, or open fix-ticket criteria), strip `ship-it:validated` from edited open tickets and open direct dependency neighbors, re-query, and route.
2. **Apply approval label manually**: Only waiver (`ship-it:validated` on `<spec>` or all open `ticket_set` tickets; `ship-it:reviewed` on `<n>` or `<spec>`). Re-query and route once applied.
3. **Stop**: End the run without changing labels.

### Verdict cross-check

Run before question triage or routing on every non-`failed` `validate`, `review`, or `final-review` return.

1. **Fetch** `gh issue view <issue> --json labels --jq '[.labels[].name]'` on the Verdict issue (`<n>` for review, `<spec>` else).
2. **Return fields**: Reject `approved` with non-`None` `Questions:`. Reject verdicts outside the role's set ([isolation.md](isolation.md#return-schema)), such as `done`, as invalid (`invalid verdict <v> for <role>`), halting before step 3.
3. **Labels**: Approval label (`approval`) is `ship-it:validated` (spec, ticket-set) or `ship-it:reviewed` (ticket, final). `approved` needs `approval` without `ship-it:changes-requested`; `changes-requested` needs `ship-it:changes-requested` without `approval`; `questions` needs neither. Exceptions:
   - **Ticket-set**: `changes-requested` needs `ship-it:changes-requested` on `<spec>`. For `approved` or `questions`, run `gh api --paginate "repos/{owner}/{repo}/issues?state=open&labels=ship-it:ticket&per_page=100" --jq '.[] | select(.pull_request == null and (.title | startswith("[<slug>]"))) | {number, labels: [.labels[].name]}'` (direct REST list, no search lag). Every open `ticket_set` ticket must appear; `approved` and `questions` need `<spec>` without `ship-it:changes-requested`, with `ship-it:validated` on `<spec>` and all for `approved`, or an open ticket lacking `ship-it:validated` for `questions`.
   - **Final `changes-requested`**: `<spec>` lacks `reviewed`, and `Issues:` names a new ticket absent from pre-dispatch `ticket_set`; `gh issue view <fix> --json state,labels,title` shows `OPEN`, `ship-it:ticket` without `ship-it:validated`, and `[<slug>]` prefix.
4. **Mismatch halt**: Route auth or network `gh` errors to `SKILL.md` § 2 `Errors`. On any failed check (including unresolved fix-ticket IDs), halt as `failed` with expected vs. observed verdict, labels, issue, and step. When all pass, update Ship-it State.

### Question triage after verification

- **Cap reached**: When `Non-approved` reached 2, run cap halt with remaining questions instead of prompting for `## Answers`.
