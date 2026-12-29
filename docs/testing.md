# Testing

This package provides a consistent set of [Composer](https://getcomposer.org/) scripts for local validation.

Tool references:

- [Actionlint](https://github.com/rhysd/actionlint) for GitHub Actions workflow linting.
- [Codespell](https://github.com/codespell-project/codespell) for spelling checks.
- [Easy Coding Standard (ECS)](https://github.com/easy-coding-standard/easy-coding-standard) for coding standards.
- [EditorConfig Checker](https://github.com/editorconfig-checker/editorconfig-checker) for EditorConfig compliance.
- [Gitleaks](https://github.com/gitleaks/gitleaks) for secret scanning.
- [Markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) for Markdown linting.
- [PHPStan](https://phpstan.org/) for static analysis.
- [PHPUnit](https://phpunit.de/) for unit tests.
- [Prettier](https://prettier.io/) for Markdown and YAML formatting checks.
- [Rector](https://github.com/rectorphp/rector) for automated refactoring.
- [Yamllint](https://github.com/adrienverge/yamllint) for YAML linting.
- [Zizmor](https://github.com/zizmorcore/zizmor) for GitHub Actions security audits.

## Automated refactoring (Rector)

Run Rector to apply automated code refactoring. This command modifies files.

```bash
composer rector
```

Preview the refactoring without modifying files.

```bash
composer rector-check
```

## Coding standards (ECS)

ECS uses PER Coding Style and the PHP 8.4 rules from `php-forge/coding-standard`. StyleCI uses the configuration that
the same package shares in `.styleci.yml`.

Check coding standards without modifying files.

```bash
composer ecs-check
```

Apply coding standard fixes. Review the changes before keeping them.

```bash
composer ecs
```

## Repository quality checks

CI runs actionlint, codespell, EditorConfig Checker, markdownlint-cli2, Prettier and yamllint through the shared
[yii2-framework/actions](https://github.com/yii2-framework/actions) quality workflow, at the version pinned in
`.github/workflows/quality.yml`. Each tool uses the default configuration stored beside its action in that repository.

`.editorconfig` covers charset, line endings, indentation and trailing whitespace only. Prettier takes the remaining
rules from the shared
[`actions/prettier/quality.json`](https://github.com/yii2-framework/actions/blob/main/actions/prettier/quality.json):
Markdown wraps prose at 120 columns (`proseWrap: always`), and `CHANGELOG.md` keeps its line breaks. To check formatting
before pushing, pass a copy of that file to Prettier.

```bash
prettier --check --config /path/to/quality.json '**/*.md' '**/*.{yml,yaml}'
```

Make actionlint and ShellCheck available on `PATH` to lint workflows locally.

```bash
composer actionlint
```

## Static analysis (PHPStan)

Run static analysis.

```bash
composer static
```

## Unit tests (PHPUnit)

Run the full test suite.

```bash
composer tests
```

The enums hold no executable code, so a code coverage report is empty. The tests compare every case name and backed
value with the expected list instead.

## Workflow security checks

CI runs zizmor and Gitleaks through the shared security workflow. Gitleaks uses its default rules. The Gitleaks scan
requires `GITLEAKS_LICENSE` in the workflow.

Make zizmor available on `PATH` to audit the workflows locally with the same pedantic persona.

```bash
composer zizmor
```

Zizmor needs GitHub API access for its online audits. Use the offline flag to run without API access.

```bash
composer zizmor -- --offline
```

Report hosted CI execution and its PHP/OS matrix separately from these local commands. Keep generated reports in ignored
`internal/`.

## Passing extra arguments

Composer scripts support forwarding additional arguments using `--`.

Run PHPUnit with a readable list of the executed cases.

```bash
composer tests -- --testdox
```

Run ECS with a different memory limit.

```bash
composer ecs -- --memory-limit=512M
```

[Back to documentation](../README.md#documentation)
