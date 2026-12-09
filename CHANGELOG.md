# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.2] - 2026-12-09

### Fixed

- `changelog-version-check.yml` skips pull requests opened by Dependabot. Dependabot never bumps `CHANGELOG.md`, so the check failed every dependency PR in every project that calls it; those bumps now ship in the next release instead

## [0.2.1] - 2026-11-19

### Fixed

- Every `ruby/setup-ruby` pin moves from a February 2026 commit to v1.342.0 (`f9c4492`). The old pin did not recognize the `ubuntu-26.04` image that `ubuntu-latest` now uses, and it did not know Ruby 3.4.9 or newer on any hosted runner, so `bundle-audit.yml`, `ruby-ci.yml` and `rails-test.yml` failed for projects on current Ruby patches. The new pin also runs on Node 24
- `self-ci.yml` audits a fixture pinned to Ruby 3.4.13 on `ubuntu-latest`, so a stale `setup-ruby` pin fails this repository's CI before a release

## [0.2.0] - 2026-11-19

### Added

- Reusable workflow: `bundle-audit.yml` fails the build on any open advisory in `Gemfile.lock`. It installs bundler-audit itself, updates the advisory database on every run, reads Ruby from `.ruby-version`, and accepts `working-directory` and `runs-on` inputs for monorepos and self-hosted runners. Honoring a project's ignore list is opt-in through `honor-ignore-list`
- `self-ci.yml` covers `bundle-audit.yml` against a clean fixture, the opt-in ignore list, and the strict default
- Repository README documenting the reusable workflows and how to call them

### Changed

- `ruby-ci.yml` runs its gem scan by calling `bundle-audit.yml`, so the two cannot drift. `bin/bundler-audit` is no longer required. **Ignore lists no longer apply by default**: a project that relied on `.bundler-audit.yml` or `config/bundler-audit.yml` to pass must set `bundler-audit-honor-ignore-list: true` (and `bundler-audit-config-file` for the Rails 8 path). The gem scan now reports as its own job, `Bundle Audit`, and `Security Scan (Ruby)` runs only when Brakeman is enabled

## [0.1.3] - 2026-08-05

### Added

- `self-release.yml` — this repository now calls its own `release.yml` on pushes to `main`, by the same remote reference every other repo uses, so releases are cut automatically instead of by hand
- `self-ci.yml` — calls `changelog-version-check.yml` on pull requests, gating the version bump that `release.yml` depends on

## [0.1.2] - 2026-08-05

### Fixed

- Org profile logo pointed at a hashed Astro asset that no longer exists, so the profile page rendered a broken image; now uses the stable `/assets/keller-solutions-logo.svg`
- ChronoMap link pointed at `evanrkeller.github.io`, which 404s since the repo moved to the org
- RouteCraft link pointed at `www.routecraft.app` instead of `flyroutecraft.com`
- Airport Code Quest was described as an "aviation trivia game"; it is a gamified logbook driven by real landings

### Changed

- Profile headline and intro reworded to lead with senior-led delivery
- KS Labs table now lists all five active products, with descriptions matching keller-solutions.com/labs
- Open source table now lists all five public repositories

## [0.1.1] - 2026-02-10

### Security

- Pin all 20 GitHub Actions references to commit SHAs to prevent supply chain attacks (#2)
- Move `${{ }}` expressions out of `run:` blocks into `env:` mappings to prevent template injection (#4)
- Add `persist-credentials: false` to all `actions/checkout` steps to prevent credential leakage (#5)

## [0.1.0] - 2026-02-10

### Added

- Reusable workflow: `ruby-ci.yml` — Brakeman, bundler-audit, importmap audit, RuboCop
- Reusable workflow: `rails-test.yml` — Rails test suite with PostgreSQL, optional Node.js, Playwright, and system tests
- Reusable workflow: `changelog-version-check.yml` — Enforces CHANGELOG version bump on PRs to main
- Reusable workflow: `release.yml` — Creates GitHub Releases from CHANGELOG with optional Sentry and New Relic markers
- Organization profile README

### Fixed

- Handle Brakeman exit code 5 (outdated version) as a warning instead of failure
- Guard against missing `bin/bundler-audit` and `package.json` in reusable workflows
- Default `.node-version` fallback when file does not exist

[Unreleased]: https://github.com/keller-solutions/.github/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/keller-solutions/.github/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/keller-solutions/.github/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/keller-solutions/.github/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/keller-solutions/.github/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/keller-solutions/.github/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/keller-solutions/.github/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/keller-solutions/.github/releases/tag/v0.1.0
