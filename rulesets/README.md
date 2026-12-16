# Rulesets

`protect-main` makes the default branch PR-only:

- No direct pushes, force-pushes or branch deletion
- Every change goes through a pull request (0 approvals needed, since a solo owner can't approve their own PR)
- All review conversations must be resolved before merge
- Squash merge only, linear history

**Required status checks are not included yet.** A required check that never runs blocks every merge. Once a repo has CI, edit the ruleset and add "Require status checks to pass" with the job names (for example `lint`, `test`, `codeql`).

## Plan limits

Rulesets on **private** repos need a paid plan (Pro, Team or Enterprise). On GitHub Free they only work on public repos. The org-wide file needs the Team plan.
