# Changelog

All notable changes to this skill are documented here.

## [1.1.0] — 2026-05-05

### Added
- `references/fields.md` — Custom field types, widgets, formatters, base fields, computed fields
- `references/javascript.md` — Libraries, Drupal behaviors, `once()`, drupalSettings, AJAX framework, custom AJAX commands
- `references/access.md` — Permissions (static + dynamic), route access (`_permission`, `_role`, `_entity_access`, `_custom_access`), custom access checker services, entity access handlers, AccessResult cacheability
- `references/twig.md` — Custom Twig extensions (functions, filters, tests), translation patterns, sandbox/security, embed/macros, debugging

### Changed
- SKILL.md reference list and load instructions updated to include the four new files

## [1.0.0] — 2026-02-10

### Added
- Initial release supporting Drupal 11.x
- SKILL.md with full Drupal 11 architecture workflow
- 13 reference files covering all major Drupal subsystems:
  - Entity API, Plugin API, Form API, Database API
  - Configuration API, Cache API, Routing, Dependency Injection
  - Event System, Hooks, Render & Theming, Security, Testing
- Version metadata in SKILL.md frontmatter (drupal_version, php_version, symfony_version, phpunit_version, examples_branch)
- Live API check instructions using api.drupal.org and drupal.org/list-changes
- Composer package support (type: claude-skill)
- GitHub Actions workflow for automated staleness detection
