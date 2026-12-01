# Agents Custom Instructions

## Invariants

Change only by explicit breaking decision.

  1. GitHub issues, labels, comments, and the feature branch are the
     only state. Nothing load-bearing lives in a session, a local file,
     or a subagent's memory.
  2. The human approves at three boundaries and merges the PR. The
     skill never merges.
  3. No author verifies their own work. Validation and review run in
     fresh context, read-only on the artifact under audit.
  4. Never guess on scope, observable behaviour, or irreversible
     architecture. Ask, or defer explicitly to a named later stage.
  5. Altitude: the Spec is high-level (behaviours, boundaries, shared
     contracts); tickets are the low-level design (touchpoints, deltas,
     acceptance criteria). Neither does the other's job.
  6. Tickets are vertical, independently verifiable slices.
  7. Portable by construction: agent-agnostic, OS-agnostic, any
     codebase, nothing required beyond git and `gh`.
  8. Convergence is structural: pass 1 is complete, pass 2+ is
     delta-only, and no gate runs a third non-approved pass without a
     human reset.
  9. Size is an invariant, not an aspiration: the byte budgets in the
     acceptance criteria are checked in the PR that changes the skill.

## Release and versioning

**Version manifest** (`skills/ship-it/version.json`):

- `version`: SemVer of the skill. The release tag is `v<version>`.
- `released`: date the version was cut, `YYYY-MM-DD`.
- `minGhVersion`: lowest `gh` the skill supports. `references/preflight.md` checks `gh --version` against it.

**SemVer bumps**:

- Major: a breaking change, including any change to an invariant.
- Minor: a compatible behaviour change, including any change to a convention.
- Patch: a fix or wording change that alters no behaviour.

**Lifecycle ownership**:

- The PR author edits `skills/ship-it/version.json` (`version`, `released`, and `minGhVersion` when a newer `gh` is needed) in the same PR that changes `skills/ship-it/`.
- `release.yml` owns the `v<version>` tag and the GitHub Release. Never create either by hand: an existing tag makes the workflow skip.

**Release automation**:

- `.github/workflows/version-check.yml` runs on a pull request that touches `skills/ship-it/**`. If the diff against the base branch lacks `skills/ship-it/version.json`, it emits a warning and a step-summary notice. It never fails the check.
- `.github/workflows/release.yml` runs on a push to `main` that changes `skills/ship-it/version.json`. It reads `version` and runs `gh release create v<version> --generate-notes`. If that tag or release already exists, it exits without publishing, so a merge publishes only when `version` is new.

**PR checklist** (a PR that changes `skills/ship-it/`):

- [ ] The PR body reports the bytes of each touched file before and after, and these invariant-9 budgets, measured with `wc -c`:
  - total over every file in `skills/ship-it/` ≤ 70,000
  - `SKILL.md` ≤ 10,000
  - `SKILL.md` + `references/isolation.md` + `references/writing.md` ≤ 25,000
- [ ] The PR leaves at least 2,000 bytes free under the 70,000-byte total, or includes a cut that achieves it.
- [ ] The PR body lists every removed or merged skill rule with the rule or file that still carries it, or `deleted: <reason>`.

- Tightening any sentence is allowed. A reworded sentence keeps every term, quantifier (such as `exactly`), and source it had. Reviewers judge meaning, not hunk count.

## Authoring standards for `skills/ship-it/`

These govern how contributors and their agents plan, write, and review changes to `skills/ship-it/`. They are not instructions for the skill at run time. The PR reviewer judges each change against them.
These authoring-time standards govern how contributors and agents plan, slice, write, and review changes to `skills/ship-it/`, not how the skill executes at run time.

- **Progressive disclosure**: Load a file or section only when the active step needs it. Always-loaded files (`SKILL.md`, `isolation.md`, `writing.md`) hold only rules every run uses.
- **Single source**: A rule lives in one file; other files cite it by anchor and never restate it, except a role's own fallback, which the role carries because it cannot load `isolation.md`. A link from an always-loaded file into a conditional file is a citation only. A PR that adds a cross-file link or load trigger reports the bytes it adds to each role's load (the files its packet names plus the `SKILL.md` load table).
- **Packet-local text**: A role-facing sentence names only packet fields, the role's own reference, or repository state, never conductor terms such as "session" or "earlier stage".
- **Self-contained steps**: Each step names its trigger, its action, and the output or next step it routes to, and does not rely on an earlier step's implicit state.
- **Explicit over implied**: Use exact quantifiers, exact refs, and a named fallback. Replace "appropriate", "as needed", and "etc." with a value, anchor, or named condition.
- **Testable rules**: State what to do with an observable pass/fail condition; a prohibition names the alternative. Prose never coaches the model ("think carefully", "be thorough").
- **Deterministic checks stay out of judgment**: Run by command whatever a command can check; name each manual check as manual.

### Stage enforcement

- **Plan and slice**: Every plan, spec, or ticket touching `skills/ship-it/` names the canonical `file#anchor` for each rule, declares any load-trigger or packet change, and budgets `wc -c` cuts upfront whenever an Invariant-9 limit or the 2,000-byte reserve would be breached.
- **Implement**: Author prose per `skills/ship-it/references/writing.md` and commands per `skills/ship-it/references/preflight.md#shell-conventions`. Before handoff, verify `wc -c` budgets, resolve every `#anchor` link, check `README.md` parity (`SKILL.md` § 1 directives, boundaries, `minGhVersion`), and sweep touched files against the rejected anti-patterns below.
- **Validate and review**: Treat any violated standard or rejected anti-pattern below in `skills/ship-it/` as a Blocker rather than a Warning or Nit.

### Best practices

- **Knowledge delta only**: State only `ship-it` protocol state, contracts, decision trees, and non-obvious failure modes. Omit baseline `git`, `gh`, Markdown, or general coding knowledge the model already has.
- **Frontmatter contract**: Keep `SKILL.md` frontmatter valid under `agentskills.io` (`name` matching directory, lowercase `a-z0-9-`, ≤ 64 chars; `description` ≤ 1,024 chars; `compatibility` ≤ 500 chars; no `<` or `>`). Retain `disable-model-invocation: true` paired with the manual-only clause in `description`, and keep all invocation triggers in `description` rather than the body.
- **Progressive disclosure**: Keep `SKILL.md` strictly to directive intake, state query, reference index, routing, and halt reporting. Load a conditional file or `#anchor` section only when the active step needs that content, embed explicit load triggers in `SKILL.md` or `isolation.md#actions`, and state negative load boundaries (`Treat links to other reference files as citations`). Always-loaded files (`SKILL.md`, `isolation.md`, `writing.md`) hold only rules every run uses.
- **Single source**: Keep each rule in one file; other files cite that rule by `#anchor` and never restate the rule, except a role's own fallback, which the role carries because the role cannot load `isolation.md`. A link from an always-loaded file into a conditional file is a citation only. A PR that adds a cross-file link or load trigger reports the bytes added to each role's load (the files named in the role's packet plus the `SKILL.md` load table).
- **Packet-local text**: A role-facing sentence names only packet fields, the role's own reference, or repository state, never conductor terms such as `"session"` or `"earlier stage"`.
- **Self-contained steps**: Each step names its trigger, its action, and the output or next step it routes to without relying on an earlier step's implicit state.
- **Calibrated freedom**: Enforce exact schemas, commands, and templates on load-bearing state (`## Ship-it State`, labels, return blocks, `--jq` filters). Guide exploration or judgment with concise principles plus a brief causal reason when a trap is non-obvious.
- **Explicit and testable rules**: Use exact quantifiers, exact refs, observable pass/fail conditions, and a named fallback. Pair every prohibition with its required alternative.
- **Deterministic checks stay out of judgment**: Run by command whatever a command can check (labels, return schemas, `wc -c` budgets, anchor links, commit ranges), and name each manual check as manual.
- **Fail loudly**: An unmet precondition returns `failed` or asks a Question. A fallback names its Warning.
- **Portable shell and harness**: Depend on no harness-specific tool names, runtime languages beyond `git` and `gh`, or POSIX-only shell syntax, following `preflight.md#shell-conventions` across POSIX and `pwsh` 7.4+.

### Rejected anti-patterns

| Anti-pattern | Reject | Write instead |
| :--- | :--- | :--- |
| **Tutorial filler** | Explaining standard `git`/`gh` flags, basic concepts, or generic coding advice. | Protocol-specific rules and non-obvious edge cases only. |
| **Kitchen-sink router** | Putting phase procedures, templates, or role internals into `SKILL.md`. | A routing row or index entry pointing to `references/<file>.md#<anchor>`. |
| **Orphan or eager references** | Reference sections with no workflow load trigger, or bare file links that invite full-file reads. | Workflow-embedded `file.md#anchor` triggers and citation-only cross-links. |
| **Buried or pushy triggers** | Putting "when to use" rules in `SKILL.md` body, or rewriting `description` for auto-invocation. | Explicit directives and the manual-only guarantee inside `SKILL.md` `description`. |
| **Model coaching & `MUST`-stuffing** | `"Think carefully"`, `"be thorough"`, or stacked `CRITICAL: ALWAYS MUST` modifiers. | Observable pass/fail rules with a one-clause causal reason where non-obvious. |
| **Vague qualifiers** | `"Appropriate"`, `"as needed"`, `"properly"`, `"if necessary"`, `"etc."`. | Exact quantifiers, enumerated sets, or a named trigger and fallback. |
| **Conductor leakage** | Role prose mentioning `"this session"`, `"earlier stage"`, or conversation history. | Packet fields, GitHub artifacts, and assigned reference sections. |
| **Fragile shell snippets** | Bash heredocs (`<<EOF`), unquoted `@me`, unpathed `find`/`rg`, pagers, unbounded `gh` lists, or blind retries. | `--body-file` temp files, `"@me"`, explicit search paths, `--no-pager`, `--limit 100`, and read-back before retry. |
| **Mechanical prose scripts** | Word counters, sentence-length parsers, or regex tests simulating prose coverage. | Direct qualitative inspection per `writing.md`. |
| **Skill-folder clutter** | Adding `README.md`, `CHANGELOG.md`, ADRs, or helper scripts inside `skills/ship-it/`. | Root-level governance (`AGENTS.md`, `README.md`) and pure `git` + `gh` workflows. |
