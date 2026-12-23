# CLAUDE.md

Guidance for coding agents in this repository.

## About

Ploetner Site TXT serves `/llms.txt` and `/.well-known/security.txt` per site in a WordPress multisite network, edited under Settings, Reading. It works for subdirectory networks, mapped domains and multi-network installs sharing one document root. Formerly `ploetner-llms-txt`: the llms.txt option and filter keep their old names, so do not rename them. `src/Server.php` answers the requests, `src/LlmsTxt.php` and `src/SecurityTxt.php` build the files (llms.txt falls back to a generated default from title, tagline and up to 25 top-level pages), `src/MuLoaderNotice.php` handles the MU-loader hint.

## Commands

```bash
composer install            # dev dependencies
composer qa                 # phpcs + phpstan + phpunit (run before every push)
composer phpcs              # WordPress Coding Standards (phpcs.xml.dist); composer phpcs:fix to auto-fix
composer phpstan            # static analysis (phpstan.neon.dist)
composer phpunit            # unit tests (tests/Unit, Brain Monkey style stubs in tests/Stubs)
composer build              # deployable tree via bin/git-release.sh (prod deps, .distignore)
npx wp-env start            # local WordPress from .wp-env.json (PHP 8.5, WP_DEBUG on)
```

## Conventions

- PHP **8.5+**, WordPress **7.0+**. Blocks are PHP-only and registered via `supports.autoRegister` (no JS build step).
- PSR-4 autoloading, namespace `lloc\PloetnerSiteTxt\` in `src/`. Keep classes small, one responsibility each.
- Everything must work per site in a multisite network: no single-site assumptions for options, CPTs or cron.
- All user-facing strings translatable with the plugin text domain; translations live in `languages/`.
- Keep PHPStan and PHPCS clean; do not add baseline entries to silence new errors.

## Branches and release

- **`dev` is the source branch** and the target of every PR. Feature branches: `feature/<name>` or `fix/<name>`, merged into `dev`.
- **`main` is generated.** `.github/workflows/pipeline.yml` assembles the deployable tree on every push to `dev` and force-pushes it to `main` as a single commit. Never commit to `main` by hand.
- CI runs PHPCS, PHPStan and PHPUnit on PHP 8.5, the version on the VPS.
- Releases: push a version tag (e.g. `v1.2.0`); `release.yml` builds the plugin zip.

## Ploetner family context

One base block theme (`ploetner-theme`) with a style variation per brand, plus one plugin per brand for its chrome and content (`ploetner-dev-blocks`, `ploetner-cloud-blocks`). Shared pieces: `ploetner-site-txt` (llms.txt, security.txt) and the `lloc/seo` library. Sites run as a WordPress multisite (ploetner.dev, ploetner.cloud, msls.co); the language switcher blocks rely on the Multisite Language Switcher.

Vault notes: `~/Claude/Projects/Code/ploetner-site-txt.md` (status, decisions) and `~/Claude/Code.md` (all repos). After significant changes add a dated line to the vault note.
