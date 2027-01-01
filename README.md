# PR from Branch

[![CI - Action](https://github.com/hayat01sh1da/pr-from-branch-action/workflows/CI%20-%20Action/badge.svg)](https://github.com/hayat01sh1da/pr-from-branch-action/actions/workflows/ci--action.yml)
[![Daily README Update](https://github.com/hayat01sh1da/pr-from-branch-action/workflows/Daily%20README%20Update/badge.svg)](https://github.com/hayat01sh1da/pr-from-branch-action/actions?query=workflow%3A%22Daily%20README%20Update%22)
[![Release - Action](https://github.com/hayat01sh1da/pr-from-branch-action/workflows/Release%20-%20Action/badge.svg)](https://github.com/hayat01sh1da/pr-from-branch-action/actions?query=workflow%3A%22Release%20-%20Action%22)

Open the pull request of a topic branch as soon as it is pushed.  
The title comes from the branch name, the description from the diff, the commit messages and your pull request template, and whoever pushed the branch is assigned.  
This action is a thin adapter over the `pr-open` command of `spreen-pr`, published [on PyPI](https://pypi.org/project/spreen-pr/), [on RubyGems](https://rubygems.org/gems/spreen-pr) and [on npm](https://www.npmjs.com/package/spreen-pr).  
Its source code is in the repository [hayat01sh1da/spreen-pr](https://github.com/hayat01sh1da/spreen-pr).

## 1. Usage

```yaml
name: Open Pull Request

on:
  push:
    branches:
      - '*/*/*'
      - '*/*/*/*'

permissions:
  contents: read
  pull-requests: write # required to open and assign the pull request

jobs:
  open:
    timeout-minutes: 5
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0 # the description needs the history
      - uses: hayat01sh1da/pr-from-branch-action@v1
```

A branch such as `octocat/issue-89/service/improve-onboarding-flow` becomes `[service] Improve Onboarding Flow`.  
Branch names need at least three parts, `{user}/{category}/{summary}`; other names fail unless you pass `title`.  
The [spreen-pr README](https://github.com/hayat01sh1da/spreen-pr#4-pull-request-descriptions) describes what goes into the description.

Later pushes leave the open pull request alone, so your edits stay. Set `update: 'true'` to rewrite its description on every push instead.

## 2. Inputs

|Input |Default |Description |
|:-|:-|:-|
|`branch-name` |the branch of the run |Topic branch. |
|`base` |the default branch |Branch to merge into. |
|`title` |from the branch name |Title. |
|`template` |`.github/PULL_REQUEST_TEMPLATE.md` |Path of the template. |
|`assignees` |whoever pushed |Comma-separated usernames to assign. |
|`draft` |`false` |Open the pull request as a draft. |
|`update` |`false` |Rewrite the description of an open pull request, including what people changed in it. |
|`dry-run` |`false` |Only write the description to `body-path`. |
|`github-token` |`github.token` |Token used to open the pull request. See § 4. |

## 3. Outputs

|Output |Description |
|:-|:-|
|`created` |`'true'` when the run opened a pull request. |
|`number` / `url` / `title` |The pull request, empty when there is none. |
|`body-path` |File that holds the generated description. |

## 4. Token & Permissions

- The built-in `GITHUB_TOKEN` is enough when the job grants `contents: read` and `pull-requests: write`, and **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests** is switched on.
- Pull requests opened with `GITHUB_TOKEN` belong to `github-actions[bot]` and hold their CI runs until someone with write access approves them. A GitHub App token or a personal access token in `github-token` avoids that; keep it in a secret.
- The runner needs `pipx`, which GitHub's own runners include.

## 5. Versioning

- `@v1` receives fixes and new features automatically; breaking changes come with a new major version. For a fixed version, pin the exact tag (`@v1.0.0`) or a commit SHA.
- Each action release pins an exact `spreen-pr` version, so existing tags keep their behaviour.

## 6. Development

The command itself lives in [hayat01sh1da/spreen-pr](https://github.com/hayat01sh1da/spreen-pr) — file behaviour issues there, and action-specific issues here.  
To set only the title and labels of a pull request you open yourself, use [PR Title from Branch](https://github.com/hayat01sh1da/pr-title-from-branch-action).  
Pushing a tag `vX.Y.Z` runs `Release - Action`, which publishes the GitHub Release from `CHANGELOG.md` and moves the floating major tag.

## 7. License

[MIT](./LICENSE.txt)
