# Upgrade Guide

## 0.5.0

### Every project (0.5.0)

Run the application on PHP `8.4` or later and raise its own `php` requirement accordingly. PHP `8.3` is no longer
supported.

No code change is needed: every enum keeps its name, cases and backed values.

## 0.4.0

### Breaking changes

- `UIAwesome\Html\Interop\BlockInterface`, `UIAwesome\Html\Interop\InlineInterface`, and
  `UIAwesome\Html\Interop\VoidInterface` were removed from this package.
- All enums in `ui-awesome/html-interop` are now plain string-backed enums and no longer implement interfaces.
- Replace interface imports with `UIAwesome\Html\Contracts\Element\*Interface`.
