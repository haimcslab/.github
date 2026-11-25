# Instructions for agents working in .github

See README.md for what this repo is. Replace this line with one paragraph on what runs from it.

## How work happens
- Work arrives as a GitHub issue. Do only what the issue asks.
- Make changes on a branch and open a pull request. Never push to main. Nothing deploys until a person merges.
- The PR description says what changed, why, how you tested it, and anything a person must do by hand (dashboard steps, secrets to add).
- Extend existing folders instead of creating parallel ones.
- Keep each PR small. If the issue needs a decision you can't make from the repo, ask in the issue instead of guessing.

## Secrets
- Never print, echo, cat or commit secrets, tokens, keys or .env files. Refer to secrets by name only.
- List the secret names a person must set in the PR description.

## .github/workflows/
**Never create, edit or delete files here.** The builder's token cannot push workflow changes, so the push fails and the work is lost. Put proposed workflow YAML in the PR description and a person adds it.

## Layout
- <folder>: <what it is, and whether a person must apply changes by hand>
