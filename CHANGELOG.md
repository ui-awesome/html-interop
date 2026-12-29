# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.5.1 Under development

## 0.5.0 December 29, 2026

- chore: remove obsolete scaffold tooling and align package maintenance checks with PHP Forge conventions.
- feat!: require PHP `8.4` and coding-standard `0.4`; add AI guidance and restore BSD-3-Clause license detection.

## 0.4.2 July 29, 2026

- chore: remove the unused Composer require checker development dependency (the package ships only standalone enums, so the tool finds no used symbols and cannot run).
- test: assert that every public enum throws ValueError for an unknown backed value in from().

## 0.4.1 July 20, 2026

- docs: remove development guide link from `README.md`.
- chore: migrate to `yii2-extensions/scaffold` consumer model with `php-forge/baseline` and `php-forge/coding-standard ^0.3@dev`.
- docs: Correct image source order in `README.md` for feature overview.
- docs: add Facebook follow badge, and update logo link in `README.md` to use an anchor tag.
- docs: update link to repository in `README.md`.
- chore: update dependencies and configuration files.
- ci: replace Super-Linter with reusable quality and security workflows, pin reusable workflow references, group Dependabot updates, and refresh project status badges.
- chore: update codespell configuration and bump baseline version to `0.1.7`.
- test: add PHPUnit contract coverage for public enum cases, backed values, and lookup behavior.

## 0.4.0 April 29, 2026

- fix: move HTML element interfaces to `ui-awesome/html-contracts` and remove interface implementation from package enums.
- docs: refresh feature overview SVGs with the current interop enum capabilities and helper-style layout.

## 0.3.1 February 21, 2026

- docs: simplify documentation for HTML element enums and clarify contract implementation details.

## 0.3.0 January 29, 2026

- feat: add `MetadataBlock` and `MetadataVoid` enums for standards-compliant HTML metadata element categories.
- fix: update copyright year in `MetadataBlock` and `MetadataVoid`.

## 0.2.2 January 28, 2026

- docs: update command syntax in `development.md` and `testing.md` for clarity and consistency.
- chore: remove the redundant ignore rule in `actionlint.yml` and update the Rector command in `composer.json`.

## 0.2.1 January 24, 2026

- fix: update the `StyleCI` badge link to the correct repository.
- chore: add `php-forge/coding-standard` to development dependencies for code quality checks.

## 0.2.0 January 6, 2026

- refactor: improve codebase performance.

## 0.1.1 March 9, 2024

- fix: change the branch alias to `1.0-dev` in `composer.json`.

## 0.1.0 March 5, 2024

- feat: initial `ui-awesome/html-interop` package structure.
