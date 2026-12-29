---
name: ui-awesome-html-interop
description: Choose, read and validate the string-backed HTML tag-name enums of ui-awesome/html-interop in PHP code. Not for rendering or sanitizing markup, validating HTML nesting, or CSS display, which belong to other packages.
license: BSD-3-Clause
---

# Work with HTML tag-name enums

## Resolve the actual package

Inspect the installed package path, reference and PHP constraint before choosing an API. This checkout currently
requires PHP ^8.4. Compare Composer installed metadata, the lockfile and actual source; modified/path repositories may
differ from a published revision. A skill installation does not install runtime dependencies.

Start with `src/Block.php` and only the related source, tests and guide needed for the task. Guides may be excluded from
Composer archives: use the installed source or matching-revision repository documentation, not an assumed latest API. Do
not use this package as a substitute for unrelated Yii widgets, database models or frontend asset management.

## Package-specific workflow

- This package provides backed string enums for tag names: Block, Inline, Lists, MetadataBlock, MetadataVoid, Root,
  Table and Voids. It does not render elements or sanitize content.

- Use the exact enum family expected by a consumer signature; a matching string value does not make two enum types
  interchangeable.

- Convert with `->value` when a string is required. Use `tryFrom()` for expected invalid external values and handle
  null; `from()` throws for invalid values.

- Lookups are exact: `Block::tryFrom('DIV')` returns `null`. Normalize the case of external input before the lookup.

- The enums do not cover every HTML tag: `option`, `optgroup`, `datalist`, `slot`, `svg` and `math` have no case. A
  `null` from `tryFrom()` means that the enum has no such case, not that the tag is invalid HTML.

- Enum grouping is a library taxonomy, not a complete HTML nesting validator or proof of computed CSS display. Check the
  renderer and browser rules separately.

## Contracts to preserve

These look like defects, but consumers depend on them. Changing one changes the public API:

- Each tag belongs to exactly one enum. Void tags are split: `base`, `link` and `meta` are only in `MetadataVoid`, the
  others only in `Voids`. A consumer that needs every void tag checks both enums.

- `Block::TEXT_AREA` is the only case whose name is not its uppercase tag name; its value is `textarea`.

- `Lists` and `Voids` are plural because PHP reserves `List` and `Void` as class names.

- The enums implement only the native `UnitEnum` and `BackedEnum` interfaces. The interfaces of earlier releases moved
  to `ui-awesome/html-contracts`; type a parameter that accepts any of them as `BackedEnum`.

## Verify the result

Execute focused examples against the inspected package and its actual dependencies. Assert normal, boundary and negative
cases with explicit failures; do not rely on disabled PHP assertions. Preserve supported PHP versions and report missing
runtime/tooling rather than changing constraints to manufacture a pass. Distinguish syntax, behavior, native skill
activation, browser integration and published distribution. Do not install dependencies or modify unrelated files
without an authorized task. Use the public AI assistance guide for example prompts; maintainer evidence stays private.
