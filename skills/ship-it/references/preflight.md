# Preflight: verify repository setup, only when needed

`ship-it` assumes an installed and authenticated `gh` CLI, a `github.com` remote, writable GitHub Issues, and the required label set.
Run this checklist only in three situations:

- The user runs `ship-it preflight` or `ship-it init`.
- A `gh` command or shell command fails during a run.
- The user runs a version directive from `SKILL.md` § 1, which runs Check 0 only.

## Checklist

Run every check, then report all findings at once and halt:

0. **Skill version**: Read `version.json` in the skill directory for installed `version`, `released` date, and `minGhVersion`. Query the latest upstream release with `gh api repos/awhipp/ship-it/releases/latest --jq '{tag: .tag_name, date: .published_at}'`. On network or API failure, report the local version details instead.
1. **`gh` version**: Run `gh --version` and require `gh` at or above `minGhVersion` from Check 0 for every flag and JSON field the skill uses. Native sub-issue and blocked-by links require `github.com` or GHES 3.19+.
2. **GitHub remote**: Run `git remote -v` and confirm a `github.com` remote exists.
3. **Authentication**: Run `gh auth status` and confirm an active login.
4. **Writable issues**: Run `gh repo view --json hasIssuesEnabled,viewerPermission`. Confirm `hasIssuesEnabled` is `true` and `viewerPermission` is `WRITE`, `MAINTAIN`, or `ADMIN`.
5. **Labels**: Run `gh label list --search "ship-it:" --limit 100 --json name`. Check truncation per [writing.md](writing.md#bounded-search-truncation), then create only missing labels from [Label set](#label-set) so existing labels keep their colors and descriptions.
6. **PowerShell session**: Read `$PSVersionTable` in the current shell only without spawning another shell. Report nothing when `$PSVersionTable` is undefined. When `PSEdition` is not `Core` or `PSVersion` is below 7.4, add an advisory finding that names the migration to `pwsh` 7.4 or later.

## Shell conventions

- **Shell floor**: Run commands in POSIX shells or `pwsh` 7.4 or later on Windows. Windows PowerShell 5.1 is unsupported.
- **Multi-line text**: Prefer a file-writing tool or a single-quoted PowerShell here-string (`@' ... '@`) over Bash heredocs or double-quoted PowerShell strings, so Markdown backticks stay literal.
- **Surgical body edits**: Fetch the body (`gh issue view <n> --json body --jq .body`) to a temporary file, edit only the target section, inspect `git --no-pager diff --no-index` (exit code `1` means differences, not failure), then run `gh issue edit <n> --body-file <path>` and delete the file.
- **PowerShell quoting**: Quote `"@me"` and `"repos/{owner}/{repo}/..."`, because PowerShell parses them as a splat and a script block.
- **Explicit-path search**: Give every `rg`, `grep`, or `find` an explicit path. Reserve pathless `grep` for pipeline filters. Unpathed `find` on Windows invokes `find.exe`.
- **Non-interactive runs**: Pass flags such as `--yes` and set `GIT_TERMINAL_PROMPT=0` (`$env:GIT_TERMINAL_PROMPT = '0'` in `pwsh`). Redirect `< /dev/null` in POSIX shells or pipe `$null | <cmd>` in `pwsh` when a command might read standard input.
- **No pagers**: Use `git --no-pager` or `--json --jq`. Otherwise set `GIT_PAGER=cat` or `GH_PAGER=cat` (`$env:` form in `pwsh`).
- **Transient write retry**: When a `gh` write fails with a GraphQL, HTTP 5xx, or timeout error, read the target back first (`gh issue view <n> --json title,body,labels,state,comments`, `gh issue list --state open --limit 100 --json number,title`, or `gh pr list --head "<branch>" --state all --json number,state,url`). Retry once only if the mutation is absent, and keep the temporary `--body-file` until then. A subagent returns `failed` on a repeated error.

## Label set

Apply at most one type label per issue, plus any applicable status and provenance labels. Create each missing label using:

```shell
gh label create "<label>" --description "<description>" --color "<color>" --force
```

| Label | Kind | Color | Description |
| :--- | :--- | :--- | :--- |
| `ship-it:map` | type | `5319E7` | Feature map of open decisions |
| `ship-it:spec` | type | `5319E7` | Published specification |
| `ship-it:ticket` | type | `5319E7` | Vertical build ticket |
| `ship-it:bug` | provenance | `D73A4A` | Addendum defect ticket |
| `ship-it:research` | type | `1D76DB` | Decision ticket resolved by reading docs or code |
| `ship-it:prototype` | type | `1D76DB` | Decision ticket resolved by a throwaway prototype |
| `ship-it:grilling` | type | `1D76DB` | Decision ticket resolved by asking the user |
| `ship-it:task` | type | `1D76DB` | Decision ticket resolved by concrete setup work |
| `ship-it:validated` | status | `0E8A16` | Passed adversarial validation |
| `ship-it:reviewed` | status | `0E8A16` | Passed independent diff review |
| `ship-it:changes-requested` | status | `D93F0B` | Unresolved validation or review blockers |
