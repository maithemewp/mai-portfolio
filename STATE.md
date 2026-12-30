# State
Updated: 2026-12-30 by Claude (Opus 5.6)

## Now

1.1.5 is the PHP guard release (`php-guard.php`, minimum PHP 8.1). It also ships the fleet "current and consistent" pass: PHPStan at level 5 with a day-one baseline (11 errors), `config.platform.php` pinned to `Requires PHP` 8.1, a prod-only `vendor/composer/installed.json`, the fleet exclusion list in `.distignore` and `.gitattributes`, and `mai-sites.json` gitignored.

## Next

- The baseline is mostly wrong docblocks: `get_post_type_args()`, `get_type_args()` and `get_tag_args()` say `@return void` but return the args array. Fixing those docblocks clears most of it.

## Blocked / waiting on

Nothing.

## Verify

- `composer install && composer stan` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- No test suite. No Herd site symlinks this plugin.

## Gotchas

- Paid plugin: pushing an annotated `X.Y.Z` tag creates the GitHub Release through `.github/workflows/release.yml`.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
- `.distignore` and `.gitattributes` must stay byte-identical to mai-accordion's (the fleet source).
