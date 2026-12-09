# Changelog

## 0.4.5 (2026-12-09)

* Changed: Rebuilt the script with `@wordpress/scripts` 37. It is now minified and ships without a source map.
* Changed: [Developers] Plugin updates no longer download development files.

## 0.4.4 (2026-12-07)

* Changed: Updated the plugin updater to version 6.0.

## 0.4.3

* Fixed: The Load More button no longer appears under Mai Post Grid on Mai Engine 2.40.0+, where grids now default to `no_found_rows` for speed. Load-more grids now opt back into the post count so the initial render has accurate pagination totals; subsequent AJAX page loads stay optimized.

## 0.4.2 (2026-04-03)

* Fixed: Remove genesis_posts_nav alongside mai_posts_nav to prevent unstyled fallback pagination from rendering below the load more button.

## 0.4.1 (2026-03-05)

* Fixed: Load more on author archives now correctly loads posts from the author instead of all posts.

## 0.4.0

* Added: Entry index support (new in Mai Engine).

## 0.3.0

* Fixed: Removed debugging function.

## 0.2.0

* Added: Mai Term Grid support.
* Added: Plugin updater.
* Changed: Use filter to determine which archives to enable load more on.
* Fixed: Key name changes.

## 0.1.0

* Initial release.
