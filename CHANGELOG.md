# Changelog

All notable changes to this skill are documented here.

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
