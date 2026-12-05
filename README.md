# raneomik/.github

Reusable GitHub Actions workflows for the `raneomik/nette-*` PHP packages.

| Workflow | Runs | Inputs |
|---|---|---|
| `php-ci.yml` | validate, audit, PSR-4, Rector / PHPStan / ECS (when the composer script exists), `composer test` | `php-versions`, `coverage`, `extensions`, `ini-values` |
| `php-coverage.yml` | `composer test-coverage`, test report, Codecov upload | `php-versions`, `upload-php-version`, `coverage`, `extensions`, `ini-values`, `flags`; secret `CODECOV_TOKEN` |
| `php-mutation.yml` | `composer infection` | `php-version`, `coverage`, `extensions`, `ini-values`; secret `STRYKER_DASHBOARD_API_KEY` |

```yaml
name: Continuous Integration
on: push
jobs:
  ci:
    uses: raneomik/.github/.github/workflows/php-ci.yml@v1
```

## Composer scripts contract

The workflows call composer scripts only; each package defines them.

| Script | Does | Used by |
|---|---|---|
| `test` | run the tests (required) | `php-ci.yml` |
| `test-coverage` | write `tests/reports/coverage.xml` and `tests/reports/junit.xml` | `php-coverage.yml` |
| `infection` | mutation testing | `php-mutation.yml` |
| `phpstan`, `rector`, `ecs` | **check only, never modify**; skipped when absent | `php-ci.yml` |
| `rector-fix`, `ecs-fix`, `fix` | apply fixes | local |
| `ci` | `rector` + `ecs` + `phpstan` + `test` | local |
| `complete` | `ci` + `infection` | local |

```json
"rector": "vendor/bin/rector --dry-run",
"rector-fix": "vendor/bin/rector",
"ecs": "vendor/bin/ecs check",
"ecs-fix": "vendor/bin/ecs check --fix",
"fix": ["@rector-fix", "@ecs-fix"]
```

## Versioning

`v1` is a moving tag: move it for compatible changes, cut `v2` for breaking ones.
