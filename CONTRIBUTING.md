# Contributing to haimcslab repos

These rules apply to every haimcslab repo that has no CONTRIBUTING.md of its own, for people and agents alike (/oc, Claude Code, opencode).

## Rules

1. Every PR links an issue (`Closes #N` or `Refs owner/repo#N`). No issue, no PR. Open the issue first.
2. Every issue is on the Lab work board: https://github.com/orgs/haimcslab/projects/1
3. Work that touches more than one repo starts as an issue in haimcslab/lab-ops. Never push to, open PRs in, or change settings of another repo; hand off with an issue there.
4. Repo create/archive/delete only through a lab-ops "Repo request" issue.
5. **Review and merge follow the tiers below.**
6. Never commit secrets; refer to them by name.
7. Agents do not edit `.github/workflows/`; propose workflow YAML in the PR description.
8. Each repo's `AGENTS.md` holds repo-specific rules and points back to this file.

## Review and merge

No single person is the merger. Anyone with write access may merge under these tiers.

| Tier | What | Who merges |
|---|---|---|
| 1 | Docs, inventory, comments, typo fixes | The author once checks pass, or any other writer |
| 2 | Code and config | After one approval from a writer other than the author. In repos with the merge bot, approving merges it. |
| 3 | Azure-applying changes, `.github/workflows/`, `oc-builder`, repo create/archive/delete (`approved` label in lab-ops) | @rlyshw |

- `/oc` PRs are authored by the bot, so any writer's approval counts.
- Label a PR `hold` to stop the merge bot.
- A PR with no review after 7 days: assign a reviewer, or close it with a comment.
- If you are not sure which tier a change is, treat it as the higher one and ask in the PR.
