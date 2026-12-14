# Implement: build, rework, and close out

## Frontier ticket

Run by the conductor only on Row 11. Evaluate open blockers per [tickets.md](tickets.md#relationships), apply the first matching step to `frontier_ticket` (`<n>`), and route per `SKILL.md` § 2–3:

1. No open ticket is unblocked: report each open ticket with its open blockers and **halt**.
2. `<n>` has `ship-it:reviewed`: when `<spec>` carries `ship-it:reviewed`, run `gh issue edit <spec> --remove-label "ship-it:reviewed"` first, then close `<n>` (`gh issue close <n> --comment "<summary>"`).
3. `<n>` has `ship-it:changes-requested`: dispatch rework (`#rework`).
4. `<n>` has an assignee: read `Handed off` in [verify.md](verify.md#ship-it-state). When `yes`, dispatch review ([verify.md](verify.md#target-ticket), [shared rules](verify.md#shared-rules)) with `<n>`'s `Fixed point`; otherwise re-dispatch `#implement`.
5. Otherwise claim `<n>` (`gh issue edit <n> --add-assignee "@me"`), record its `Fixed point`, and dispatch `#implement`.

## Implement

Build exactly what one ticket describes.
The ticket body, its spec body (`gh issue view <n> --json body --jq .body`), and settled `## Answers` are the only requirements.

### Process

#### 1. Branch and settled decisions

1. Read `origin/<default-branch>` and `origin/<branch>` from local refs under the [dispatch packet](isolation.md#tier-1-dispatch-packet) rules. Check out `<branch>` when `origin/<branch>` resolves; otherwise create it from `origin/<default-branch>` and push it (`git push -u origin <branch>`).
2. Fetch `## Answers` once via `gh issue view <n> --json comments --jq '[.comments[] | select(.body | startswith("## Answers")) | .body]'`. Fold settled decisions from the latest comment into the ticket body by surgical edit before coding (and the spec body on shared-contract changes).

Only `review` toggles `## Consolidation checklist` boxes after verification; keep every `- [ ]` untouched.

#### 2. Verify

Tailor verification to the change type:

- **Reproduce defects first**: For `fix` features or `ship-it:bug`, run the reproduction seam (spec `## Testing seams` or bug `## Reproduction seam`) to confirm failure first.
- **Red-Green**: Write a failing test first for each testable criterion.
- **Direct checks elsewhere**: For docs, config, assets, or runnerless repos, verify each criterion with linters, type checks, builds, CLI checks, or inspection.
- **Scope**: Run touched-module suites, named edge cases, and external caller sweeps on signature or contract changes.

#### 3. Check as you go

Before handoff, run the full scope above and complete every `## Consolidation checklist` item.
Sweep for negative invariants and transient references ([Universal Testing Standards](writing.md#universal-testing-standards)) with targeted search across code, tests, comments, docstrings, and docs.

#### 4. Ask instead of guessing

Never edit or reinterpret criteria, low-level design, root causes, or reproduction seams.
When any conflict with active code or leave a decision unwritten:

1. Post the question on the ticket.
2. Push any commits, and discard uncommitted work.
3. Unassign yourself: `gh issue edit <n> --remove-assignee "@me"`.
4. Return `questions`.

#### 5. Commit, push, and hand off

- Stage only ticket files (`git add <file>...`).
- Commit as `<type>(<slug>): <summary> (#<ticket>)` (`<type>` is the branch prefix before `/`), and push every commit.
- Post the handoff (`gh issue comment <n> --body-file <file>`), and return `done`, leaving the ticket assigned and open:

```markdown
## Handoff
- **Commits**: <sha list>
- **Verification**: <tests run and results, or each criterion and checklist item with its direct check>
```

## Rework

Resolve every Blocker in the latest review of a `ship-it:changes-requested` ticket per [Implement](#implement), except:

1. Check out `<branch>`; read the latest `## Review:` report and any later `## Answers`, folding settled decisions as in Implement step 1.
2. Fix every Blocker and sweep every unchecked checklist item, adding a test or direct check for each. A Blocker is also a trigger for [Ask instead of guessing](#4-ask-instead-of-guessing).
3. Commit and push as in Implement, then post `## Rework`:

```markdown
## Rework
- **Commits**: <sha list>
- **Fixes**: <each Blocker and swept item, fix summary, and check result>
```

4. Run `gh issue edit <n> --remove-label "ship-it:changes-requested" --add-assignee "@me"` and return `done`.

## Close-out

### Close-out setup

Never merge the pull request. Both modes read `origin/<default-branch>` and `origin/<branch>` from local refs under the [dispatch packet](isolation.md#tier-1-dispatch-packet) rules, check out `<branch>`, and query closed tickets (`gh issue list --label "ship-it:ticket" --search "[<slug>] in:title" --state closed --limit 100 --json number,title,labels,stateReason`), checking truncation per [writing.md](writing.md#bounded-search-truncation) and keeping `[<slug>]`-prefixed `COMPLETED` issues.

- **Closing entries**: List completed non-bug tickets as `Closes #<n>` (with title) in the main closing list, and `ship-it:bug` tickets as `- #<n> (<title>) - Closes #<n>` under `### Addendum Bugs`.
- **Repository checklist**: Inspect target-repository guidance documents (instruction files, contributing guides, or pull request templates) for pull request checklist requirements and satisfy them dynamically against `origin/<default-branch>..HEAD` without hardcoding repository-specific metrics.
- **Publish**: Write the body to a temp file and pass it with `--body-file <file>`. After the pull request is created or edited, return `done` with `Evidence: None`.

### Initial close-out

Run after final review approves. Read the spec body for the title gist, then open the pull request with a body holding the main closing list (all completed non-bug tickets, `Closes #<spec>`, and distinct `Closes #<source>` from `## Source`), `### Addendum Bugs` when completed bug tickets exist, and the repository checklist:

```shell
gh pr create --base <default-branch> --head <branch> --title "[<slug>] <spec gist>" --body-file <file>
```

### Pull request sync

Edit only the `OPEN` pull request body. Never match tickets from commit messages or merge. After the [close-out setup](#close-out-setup):

1. Query `gh pr list --head "<branch>" --state open --json number,body,url`. When no `OPEN` pull request exists, return `failed` with `Evidence: None`.
2. Select the completed closed tickets lacking `Closes #<n>` (not followed by another digit) in the pull request body (`unsynced_tickets`). When `unsynced_tickets` is empty, return `failed` with `Evidence: None`.
3. Preserve all other body text, and append the missing closing entries, creating `### Addendum Bugs` when absent.
4. Satisfy the repository checklist, write the updated body to a temp file, and run `gh pr edit <pr> --body-file <file>`.
