# .github

Org-level default community health files. GitHub shows these in every haimcslab repo that has no file of its own. Requested by Riley so agentic work in every repo (/oc, local Claude Code, local opencode) follows the same structure. Trigger: PRs landing in some repos with no linked issue.
Contents to hydrate with /oc after creation:
- `CONTRIBUTING.md` with these rules:
  1. Every PR links an issue (`Closes #N` or `Refs owner/repo#N`). No issue, no PR. Open the issue first.
  2. Every issue is on the Lab work board: https://github.com/orgs/haimcslab/projects/1
  3. Work that touches more than one repo starts as an issue in haimcslab/lab-ops. Never push to, open PRs in, or change settings of another repo; hand off with an issue there.
  4. Repo create/archive/delete only through a lab-ops "Repo request" issue.
  5. **Review and merge follow the tiers below.** (See `CONTRIBUTING.md`, "Review and merge".)
  6. Never commit secrets; refer to them by name.
  7. Agents do not edit `.github/workflows/`; propose workflow YAML in the PR description.
  8. Each repo's `AGENTS.md` holds repo-specific rules and points back to this file.
  Align wording with `haimcslab/oc-builder/templates/AGENTS.md` and lab-ops `AGENTS.md`.
- `.github/pull_request_template.md`: sections "Linked issue" (required), "What changed", "How it was tested", "Agent" (/oc, Claude Code, opencode, human), "Cross-repo impact".
- `AGENTS.md`: says this repo holds org defaults only.
Note: the `.github` repo must be **public** for its defaults to apply to other repos (GitHub docs: "A repository for default files cannot be private."). This workflow creates it private; Riley switches visibility after review. Because a public repo should not run jobs on the self-hosted runner, remove the seeded `/oc` caller before making it public, or keep the repo private until hydration is done.
Context: project thread "Set org-wide contribution rules".

Created from https://github.com/haimcslab/lab-ops/issues/30.
