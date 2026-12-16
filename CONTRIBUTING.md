# Contributing

These rules apply to every thermal-labs repository, for people and AI agents alike.

1. **Never push to `main`.** Work on a branch and open a pull request. `main` is protected by a ruleset.
2. **One change per PR.** Keep it small enough to review in a few minutes.
3. **CI must pass.** Lint, tests and security scans run on every PR. Do not skip, disable or weaken a check to get green.
4. **Fill in the PR template**, including the privacy checklist.
5. **Squash merge.** The PR title becomes the commit message, so make it clear.
6. **No secrets in git.** Use environment variables or the secret store. If a secret is committed, rotate it, then remove it.
7. **New dependencies need a reason** in the PR description. Renovate keeps existing ones current.
8. **Big decisions get a record.** Write a short decision record (ADR) in the repo's `docs/decisions/` before or with the change.
