# raneomik/php-ci

Reusable GitHub Actions workflows for PHP packages.

| Workflow | Runs | Inputs |
|---|---|---|
| `php-ci.yml` | validate, audit, PSR-4, Rector / PHPStan / ECS (when the composer script exists), `composer test`; DressCode once on PHP 8.5 when `dresscode.neon` exists | `php-versions`, `coverage`, `extensions`, `ini-values` |
| `php-coverage.yml` | `composer test-coverage`, test report; Codecov and Coveralls uploads, each when its secret is given | `php-versions`, `upload-php-version`, `coverage`, `extensions`, `ini-values`, `flags`, `test-report-format`; secrets `CODECOV_TOKEN`, `COVERALLS_REPO_TOKEN` (both optional) |
| `php-mutation.yml` | `composer infection` | `php-version`, `coverage`, `extensions`, `ini-values`; secret `STRYKER_DASHBOARD_API_KEY` |

```yaml
name: Continuous Integration
on: push
jobs:
  ci:
    uses: raneomik/php-ci/.github/workflows/php-ci.yml@v1
```

## DressCode

With a `dresscode.neon` at its root, a package gets a `dresscode check` job in `php-ci.yml`: style, and with
the sets `modernizations` and `deprecations` in `use:`, the upgrades to newer PHP. DressCode is installed apart
(`composer create-project`), never as a dev dependency: it needs PHP 8.4+, the package may target less.
Locally: `composer global require dresscode/dresscode`, the global `vendor/bin` on `$PATH`.

```neon
use: [psr12, modernizations, deprecations]
```

## Coveralls

Off unless the caller passes `COVERALLS_REPO_TOKEN` (the repository's token on coveralls.io). With `flags`, the
upload is a parallel one: a caller calling `php-coverage.yml` several times for one commit closes the build once
they are all done:

```yaml
  coveralls:
    needs: [coverage-apcu-semaphore, coverage-files-flock]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - uses: coverallsapp/github-action@v2
        with:
          github-token: ${{ secrets.COVERALLS_REPO_TOKEN }}
          parallel-finished: true
          carryforward: apcu-semaphore,files-flock
```

## Composer scripts contract

The workflows call composer scripts only (DressCode aside, run from `dresscode.neon`); each package defines them.

| Script | Does | Used by |
|---|---|---|
| `test` | run the tests (required) | `php-ci.yml` |
| `test-coverage` | write `tests/reports/coverage.xml` and `tests/reports/junit.xml` | `php-coverage.yml` |
| `infection` | mutation testing | `php-mutation.yml` |
| `phpstan`, `rector`, `ecs` | **check only, never modify**; skipped when absent | `php-ci.yml` |
| `rector-fix`, `ecs-fix`, `fix` | apply fixes | local |
| `dresscode`, `dresscode-fix` | DressCode check / fix, a global install (see DressCode); CI runs its own | local |
| `ci` | `rector` + `ecs` + `phpstan` + `test` | local |

```json
"rector": "vendor/bin/rector --dry-run",
"rector-fix": "vendor/bin/rector",
"ecs": "vendor/bin/ecs check",
"ecs-fix": "vendor/bin/ecs check --fix",
"fix": ["@rector-fix", "@ecs-fix"],
"dresscode": "dresscode check",
"dresscode-fix": "dresscode fix"
```

## Versioning

`v1` is a moving tag: move it for compatible changes, cut `v2` for breaking ones.
