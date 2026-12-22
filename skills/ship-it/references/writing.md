# Writing and Clarity Standard

This standard defines three core authoring rules for `ship-it`.

## Core Rules

| Rule | Requirement |
| :--- | :--- |
| **1. Sentence Brevity** | Express at most one idea or instruction per sentence. Keep phrasing tight without wandering compound clauses. |
| **2. Controlled Vocabulary** | Use one consistent term per concept across all files. State explicit antecedents instead of bare pronouns like "this" or "it". |
| **3. Single Source of Truth** | State each requirement, contract, or decision once in its canonical section. Reference parent sections from child `ship-it` artifacts instead of restating parent content. |

## Application Across Artifacts

Apply these three rules across all `ship-it` documentation, maps, specs, tickets, validation reports, and reviews.
Scope Rule 3 cross-referencing to `ship-it` GitHub artifacts, commit subjects (`(#<ticket>)`), and pull request descriptions and closing lists rather than durable source files.
Apply section-scoped precedence inside tickets:
- **Ticket acceptance criteria**: Prioritize self-contained verification over cross-referencing under Rule 3 while preserving controlled vocabulary under Rule 2.
- **Slice goal and low-level design**: Prioritize cross-referencing under Rule 3 over restatement inside `## Slice goal` and for spec-owned contracts inside `## Low-level design`, while keeping slice-local `Design deltas` concrete.

Every template section accepts `Not applicable, because <reason>.` in place of content.

Evaluate the three Core Rules qualitatively by direct inspection. Never write scripts to count words, parse sentence lengths, or measure text metrics. Mechanical word counters optimize for arbitrary metrics instead of reader clarity and waste tool turns.

## Universal Testing Standards

### Ticket-naming prohibition

Never name test or source files after issue numbers (such as `ticket-18.test.js`).
Tests outlive issues.
Organize tests by domain, module, or feature seam (such as `tests/auth.test.ts`).

### Ad-hoc test harness prohibition

Never invent test runners or string-matching scripts to simulate coverage for non-code changes.
A string match passes whenever the text exists, so it proves presence rather than behavior.

### Transient-reference prohibition

Omit `Spec § ...` citations, ticket identifiers, and `#<n>` issue references from product code, tests, code comments, docstrings, and repository documentation files.
Follow local repository rules when `CONTRIBUTING.md`, style guides, or repository conventions explicitly require issue references in comments or tests.
Exempt Git workflow records from this prohibition: commit subjects (`(#<ticket>)`), pull request descriptions, and closing lists retain required traceability.

## Shell conventions

- **One command per call**: Each shell call runs exactly one `git` or `gh` command. Never chain commands with `&&`, `||`, or `;`, pipe into another program, use `$(…)`, assign a variable or environment value, prefix `cd <dir>`, loop, or use a heredoc. Instead, make separate calls, use literal values read from prior output, use `--json --jq` or git flags (`--format`, `-q`) in place of `| head` or `| tail`, and retry as a new call after reading the error. Approval layers judge a whole call, so one network or write command makes every read bundled with it prompt.
- **Payloads**: Write multi-line text to a temporary file, pass `--body-file <path>`.
- **`--jq` filters**: Single-quote the whole filter and write jq string literals in double quotes.
- **Title prefix**: Prefix every issue and pull request title with `[<slug>]`.
- **Branches**: Use `git checkout --no-track -b <branch> origin/<default-branch>` to create, `git checkout --no-track -B <branch> origin/<branch>` to check out an existing branch, and `git push origin <branch>` for every branch push, avoiding upstream tracking and `.git/config` writes. After every initial or follow-up `git push origin <branch>` that exits `0`, run `git update-ref refs/remotes/origin/<branch> refs/heads/<branch>` as a separate standalone command so `origin/<branch>` stays present and current on `--single-branch` clones. Never run `git update-ref` when `git push origin <branch>` exits non-zero, so `origin/<branch>` never points to an unpushed commit.
- **Other conventions**: Read [preflight.md](preflight.md#shell-conventions) when a command misbehaves.

## Bounded search truncation

Check the returned item count after every `gh` query that specifies `--limit 100`.

- **Threshold warning**: Emit `"Warning: Search returned 100 results; GitHub search may be truncated."` whenever the query returns 100 items.
- **Subagent reporting**: Embed that warning inside the GitHub output of isolated subagents (`### Warnings` for `validate`, `## Review: Final` for `final-review`, or the pull request body for `close-out`). Subagents continue, because a truncated audit list narrows coverage instead of recreating artifacts.
