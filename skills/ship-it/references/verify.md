# Verify: audit a spec, ticket set, ticket, or feature branch

## Shared rules

- **Read-only**: Never edit the audited artifact, except named checklist toggles.
- **Zero assumption**: Record a Question when an omitted requirement fact blocks judgment; never infer intent or assume edge-case safety.
- **Command-backed Blockers**: Before raising a Blocker on a repo or environment fact, run a read-only command this pass and cite output.
- **Pass 1 is complete**: Map every spec behaviour, Decision Register entry, and Deferred entry to the artifact.
- **Delta-only when directed**: Under the [delta-audit directive](isolation.md#delta-audit-directive), raise nothing outside its scope.
- **Altitude**: `Target: spec` forbids low-level detail (paths, internal functions, slice flags outside `## Decision Register`; public contracts and `Reproduction seam` commands exempt). Altitude breaches on either target are Blockers, including missing `Target: ticket-set` detail (no exact touchpoints, pointer-only `Design deltas`, non-self-contained criteria). `Not applicable, because <reason>.` is valid content.
- **Prose**: Local guides override [Core Rules](writing.md#core-rules); other breaches are validation Warnings/review Nits. Ambiguity, contradictions, [Universal Testing Standards](writing.md#universal-testing-standards), [shell conventions](writing.md#shell-conventions), and [bounded-search truncation](writing.md#bounded-search-truncation) are Blockers.
- **Reports**: Render populated subsections only (`**<B|W|Q|S|D>-<n>** [<anchor>]: <text>`), post report, and return URL in `Evidence:` ([isolation.md](isolation.md#return-schema)). Clean pass-1 validation posts nothing (`Evidence: None`); clean pass 2+ posts only `## Validation: <Spec|Ticket set>` and `**Verdict**: Validated`.

### Severity and outcomes

| Severity | Test | Effect |
| :--- | :--- | :--- |
| **Blocker** | Wrong, incomplete, unverified, or contradicts requirements, settled decisions, invariants, or active code. | `changes-requested` (plus Questions); add `ship-it:changes-requested` to `<spec>` or ticket. |
| **Question** | Needed fact is unwritten with no unambiguous code or spec default. | `questions` when no Blocker; no label. |
| **Warning** | Non-overridden Core Rules breach, harmless repetition, unambiguous inherited default (name default/anchor), or belated note on unchanged surface (validation only). | Advisory. |
| **Nit** | Non-overridden Core Rules breach, typo, or naming fix on a correct diff. Review only. | Report only. |

Warnings, Nits, or nothing: `approved`, adding `ship-it:validated` (validation) or `ship-it:reviewed` (review).
`Target: ticket-set`: add `ship-it:validated` to open tickets lacking Blockers/Questions, strip `ship-it:validated` from cited tickets, and add `ship-it:changes-requested` to `<spec>`.
The conductor closes reviewed tickets.

## Target: spec

- **Checks**: Contradictions with requirements, settled decisions, invariants, or active code on `origin/<default-branch>` at `Base` (fetch only if `Base` is absent or unresolvable locally; fall back to local `HEAD` with one Warning if fetch fails). Check boundaries, contracts, repo instruction files, ADRs, source fidelity, traceability, test seams, and altitude.
- **Spec altitude**: Raise Blockers/Questions only where two implementers could disagree on a cross-component boundary, contract, or invariant; exempt `## Deferred to slicing` unless contradicting requirements, settled decisions, invariants, or code.
- **Unimplemented requirements**: Treat as work to build; raise a Blocker only when the spec misstates existing code.
- **Pass 2+**: Limit edit surface to sections cited in latest report and later `## Answers`.
- **Report**: `## Validation: Spec`, `**Verdict**: Validated | Changes requested | Questions pending`, then `### Blockers`, `### Warnings`, `### Clarifying Questions`, on `<spec>`.

## Target: ticket-set

- **Checks**:
  - Contradictions, named files, symbols, and callers against active code on `<branch>` (if `<branch>` or `origin/<branch>` resolves locally) or `origin/<default-branch>` at `Base` (fetch only if `Base` is absent or unresolvable locally; fall back to local `HEAD` with one Warning if fetch fails).
  - Design completeness: concrete `Touchpoints`, actionable `Design deltas` with sibling-ticket boundaries, and caller edge cases.
  - Altitude: cite each spec-owned contract by `Spec §`, never restating it.
  - Traceability: pass 1 maps every spec behaviour, Decision Register entry, and Deferred entry to an open or `COMPLETED` ticket and flags unrequested work.
  - Slicing: check [Granularity](tickets.md#granularity-thresholds) and [Slicing anti-patterns](tickets.md#slicing-anti-patterns) (anti-patterns are Blockers).
  - Bug tickets use [bug template](tickets.md#bug-preparation) and skip design/slicing checks.
  - Consolidation checklists: required on feature tickets quantifying over an unnamed enumerable set, forbidden on bugs; pre-checked `- [x]` items are Blockers unless `ship-it:reviewed`, `ship-it:changes-requested`, or prior `## Review: Ticket` exists.
- **Pass 2+**: Deep-audit only unvalidated open tickets and open direct dependency neighbors ([Relationships](tickets.md#relationships)); downgrade belated notes on untouched validated tickets to Warnings.
- **Report**: `## Validation: Ticket set` (spec format) on `<spec>`, tagging bullets `[#<n>, ...]` with affected open tickets.

## Target: ticket

Audit one ticket's diff. Return `failed` if packet fixed point is missing/unresolvable or `<fixed-point>...HEAD` is empty.

1. Fetch and check out `<branch>`; survey `git --no-pager diff --stat <fixed-point>...HEAD`. On pass 2+, inspect `<prev-head-sha>..HEAD` (latest `**Audited**:`) or `## Rework` commits, else `<fixed-point>..HEAD` (check folded edits against `<fixed-point>..HEAD` if `HEAD` unchanged).
2. Check `## Handoff`/`## Rework` verification evidence; missing evidence is a Blocker.
3. Run [diff axes](#diff-axes), touched-module suites, named edge cases, and external caller sweeps on signature/shared-contract changes.
4. Verify `- [ ]` items and `- [x]` regressions in `## Consolidation checklist` (failures: `### Spec` Blockers); never approve unchecked items. Toggle verified items once (`gh issue edit <n> --body-file <file>`).
5. Post `## Review: Ticket #<n>` on the ticket, even on a clean pass 1.

## Target: final

Audit the feature diff once all tickets close; fixed point is `git merge-base origin/<default-branch> HEAD`. Read no closed-ticket comments. Return `failed` if merge-base fails or diff is empty.

1. Fetch `origin/<default-branch>` and `<branch>`, check out `<branch>`, survey `git --no-pager diff --stat <merge-base>...HEAD`. Inspect `<merge-base>..HEAD` on full runs, or `<prev-head-sha>..HEAD` (latest `## Review: Final` `**Audited**:`) on delta runs (else `<merge-base>..HEAD`; check folded edits if `HEAD` unchanged).
2. Run spec `## Testing seams` and closed tickets' criteria (missing: Blocker); on delta runs, re-run changed checks, prior failures, and criteria of tickets closed since latest `## Review: Final` (all closed if none).
3. Run [diff axes](#diff-axes), checking observable behaviours and Decision Register entries for dead code/naming drift; on delta runs, verify newly closed tickets, raising only uncleared prior findings, delta/ticket defects, and cross-ticket regressions.
4. Post `## Review: Final` on `<spec>` (`**Audited**:` spans full `<merge-base>..<head-sha>`), adding `ship-it:reviewed` to `<spec>` when approved.
5. On Blockers, create `[<slug>] Ticket: Fix <gist>` (`ship-it:ticket`, `--parent <spec-id>`) covering every Blocker and list in `Issues:`, per [ticket template](tickets.md#ticket-template) (`## Slice goal` quotes Blocker, cites `Spec §`; settled guidance enters criteria).
### Diff axes

- **Standards**: Read `CONTRIBUTING.md`, style guides, and linter config (skip linter-caught issues); flag ticket-numbered files, ad-hoc harnesses, and transient references as [Universal Testing Standards](writing.md#universal-testing-standards) Blockers.
- **Spec**: Audit against spec design and ticket `## Low-level design`/`## Acceptance criteria` (bugs: `## Root cause`, `## Reproduction seam`, `## Acceptance criteria`); quote requirement per divergence.

Review report: `## Review: <Ticket #n | Final>`, `**Verdict**: Approved | Changes requested | Questions pending`, ``**Audited**: `<fixed-point>..<head-sha>` (<diff stat>; <verification summary>)``, `### Standards` (S-n, `[<file#Lx>]`), `### Spec` (D-n, `[<spec § heading>]`), `### Clarifying Questions` (Q-n). Clean passes keep first three lines; `**Audited**:` always spans full range.

## Gate control

Conductor only on gate rows; verification roles skip Gate control.

### Comment cache

Cache `<n>`'s comments in `SKILL.md` § 2's snapshot (discarded at halt, turn end, `#cap-halt` re-query, or `Conflict`):

- **Lookup**: On miss, run `gh issue view <n> --json comments --jq '[.comments[] | {url, body}]'`. Serve `## Ship-it State` (`last` on `<spec>`), `## Answers`, `## Auto-resolved Decisions`, and latest `## Validation:`/`## Review:` report.
- **Updates**: Update `## Ship-it State` `{url, body}` in place on create (`gh issue comment` URL) or `PATCH`. Invalidate `<n>`'s non-State cache when `Evidence:` targets `<n>` or conductor posts `## Answers`/`## Auto-resolved Decisions` on `<n>` (keep `## Ship-it State`).

### Ship-it State

Only the conductor writes `## Ship-it State` (one comment on `<spec>`); routing, counts, handoff, cross-check, fixed-point, and state never read reports.

- **Lookup**: Read `last` `## Ship-it State` `{url, body}` on `<spec>` via [Comment cache](#comment-cache) (full body).
- **Contents**: Gate rows `spec-validation`, `ticket-set-validation`, `final-review` (`Passes`, `Non-approved`), and ticket rows `#<n>` (`Fixed point`, `Handed off` `yes`|`no`, `Passes`, `Non-approved`), starting at 0.
- **Writes**: Create via `gh issue comment` (save URL), edit via `gh api -X PATCH "repos/{owner}/{repo}/issues/comments/<id>" -F body=@<file>` (`<id>` ends `url`), delete temp file, updating [Comment cache](#comment-cache) in place. Update only when:
  - **Verdict passes cross-check**: `Passes` + 1; `changes-requested`/`questions` adds 1 to `Non-approved`. `approved` zeroes both per gate (next cycle starts at pass 1).
  - **Ticket handed off**: Before `implement` lacking `Fixed point`, record sha from `git ls-remote origin refs/heads/<branch>` (else `git rev-parse origin/<default-branch>`). Set `Handed off` to `yes` on `implement` `done`.
  - **Human gate reset** (cap halt choice 1): `Non-approved` becomes 0; `Passes` stays so later passes stay delta-only.
- **Missing comment**: Create with zero counts; report at next halt. Halt and ask if a ticket under review lacks `Fixed point`.
- **Labels win**: A gate carrying its approval label is closed regardless of counts.

### Two-pass cap

Pass 1 is full unless `final-review` has an `OPEN` branch pull request; that run and pass 2+ carry delta-audit directive.
Rows 5–7, 9, 11 (Steps 3–4), and 12 check `Non-approved` first; at 2, run `#cap-halt` (`changes-requested` and `questions` both count).

Before verification dispatch, read `Passes` and pass [delta audit](isolation.md#delta-audit-directive) and fixed point per [Tier 1](isolation.md#tier-1-dispatch-packet) or [Tier 2](isolation.md#tier-2) (omit elsewhere).

### Cap halt

Name gate and issue, link latest report ([Comment cache](#comment-cache)), list unresolved findings and `Questions`, and offer exactly three choices (interactive tool or plain text before turn end):

1. **Reply with guidance**: Post `## Answers` on gate issue, fold into targets (spec, open tickets, ticket + spec on contract changes, or open fix-ticket criteria), strip `ship-it:validated` from edited open tickets and open direct dependency neighbors; re-query and route.
2. **Apply approval label manually**: Waiver only (`ship-it:validated` on `<spec>` or all open `ticket_set` tickets; `ship-it:reviewed` on `<n>`/`<spec>`). Re-query and route once applied.
3. **Stop**: End the run without changing labels.

### Verdict cross-check

Run before question triage or routing on non-`failed` `validate`, `review`, or `final-review` returns.

1. **Fetch** `gh issue view <issue> --json labels --jq '[.labels[].name]'` on Verdict issue (`<n>` for review, `<spec>` else).
2. **Return fields**: Reject `approved` with non-`None` `Questions:` and non-role verdicts ([isolation.md](isolation.md#return-schema)) as `invalid verdict <v> for <role>`, halting before step 3.
3. **Labels**: `approval` = `ship-it:validated` (spec, ticket-set) or `ship-it:reviewed` (ticket, final): `approved` needs `approval` without `ship-it:changes-requested`; `changes-requested` needs `ship-it:changes-requested` without `approval`; `questions` needs neither. Exceptions:
   - **Ticket-set**: `changes-requested` needs `ship-it:changes-requested` on `<spec>`. On `approved`/`questions`, run `gh api --paginate "repos/{owner}/{repo}/issues?state=open&labels=ship-it:ticket&per_page=100" --jq '.[] | select(.pull_request == null and (.title | startswith("[<slug>]"))) | {number, labels: [.labels[].name]}'` (no search lag); all open `ticket_set` tickets must appear, `<spec>` lacks `ship-it:changes-requested`, with `ship-it:validated` on `<spec>` and all (`approved`) or an open ticket lacking `ship-it:validated` (`questions`).
   - **Final `changes-requested`**: `<spec>` lacks `reviewed`; `Issues:` names a new ticket absent from pre-dispatch `ticket_set`, and `gh issue view <fix> --json state,labels,title` shows `OPEN`, `ship-it:ticket`, no `ship-it:validated`, and `[<slug>]` prefix.
4. **Mismatch halt**: Route auth/network `gh` errors to `SKILL.md` § 2 `Errors`. On failed checks (or unresolved fix-ticket IDs), halt `failed` with expected vs. observed verdict, labels, issue, and step. When all pass, update Ship-it State.

### Question triage after verification

- **Cap reached**: At `Non-approved` 2, run `#cap-halt` with remaining questions instead of prompting `## Answers`.
