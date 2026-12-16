# thermal-labs/.github

Shared defaults for every repository in the thermal-labs organization.

GitHub uses the files here for any repo in the org that does not have its own copy:

| File | What it does |
| --- | --- |
| `pull_request_template.md` | Pre-fills every new pull request |
| `ISSUE_TEMPLATE/` | Bug and feature forms on the "New issue" page |
| `SECURITY.md` | How to report a vulnerability privately |
| `CONTRIBUTING.md` | Ground rules for humans and AI agents opening PRs |

`rulesets/` is not read by GitHub automatically. Those JSON files are imported by hand:

- `protect-main.repo.json`: per repository, Settings > Rules > Rulesets > New ruleset > Import a ruleset
- `protect-main.org.json`: once for the whole org (Team plan), Org Settings > Repository > Rulesets > New ruleset > Import a ruleset

This repository must stay **public**. GitHub ignores a private `.github` repo for org defaults. Nothing secret belongs here.
