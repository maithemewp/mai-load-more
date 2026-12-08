# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

0.4.4 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass, unreleased:

- @wordpress/scripts 37, `build/` rebuilt. The old committed build was a development build with a source map; it is now the minified production build.
- PHPStan at level 5 with a day-one baseline (15 errors, mostly Mai Engine functions PHPStan cannot see).
- `config.platform.php` pinned to `Requires PHP` 8.2.
- Fleet `.distignore` and `.gitattributes` (source: mai-accordion), `mai-sites.json` gitignored.

## Next

- Patch release with this pass, when Mike approves it.

## Blocked / waiting on

- 10 dev-only npm advisories come pinned inside @wordpress/scripts 37.3.0 (markdownlint-cli, npm-packlist). No fix short of a wp-scripts release. `npm audit --omit=dev` is clean.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-load-more` prints only the plugin name, apart from the npm advisories above.
- `composer install && composer stan` reports no errors.
- No automated tests. By hand on a Mai Engine site: a Mai Post Grid with the `mai-grid-load-more` class shows a Load More button, and clicking it appends the next page (12 to 24 entries with defaults and 24 posts).

## Gotchas

- The plugin has no blocks. It hooks Mai Engine grids and archives; archives opt in with the `mai_load_more_archive_should_run` filter.
- `npm run build` is the production build. Never commit the output of `npm start`.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
