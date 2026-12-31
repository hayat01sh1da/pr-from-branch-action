# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-31

### 1. Added

- Initial composite action **PR from Branch**: runs the pinned `spreen-pr` 0.2.0 from [PyPI](https://pypi.org/project/spreen-pr/) to open the pull request of a pushed topic branch.
- The title comes from the branch name, the description from the diff, the commits and the pull request template, and whoever pushed is assigned.
