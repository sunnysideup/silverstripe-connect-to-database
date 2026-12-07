# Breaking changes: 5 -> main

Compared: `5` (f008734) -> `main` (009ff17), generated 2026-12-07.

## Summary

The only breaking change is that the module now requires `silverstripe/framework` `^6.3.10`. Branch `5` had no framework requirement.

## Breaking changes

### Composer

- `composer.json` now requires `silverstripe/framework: ^6.3.10`. Branch `5` required nothing.
  - Likely to break: sites on Silverstripe 4 or 5 can no longer install or update this module. Composer will report a conflict.
  - Fix: upgrade the site to Silverstripe framework 6.3.10 or later before switching, or stay on branch `5`.
- The empty `require-dev` section was removed. This has no impact on consumers.
