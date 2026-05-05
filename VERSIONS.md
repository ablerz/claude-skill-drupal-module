# Version Compatibility Matrix

| Skill Version | Branch | Drupal | PHP   | Symfony | PHPUnit | Examples Branch |
|---------------|--------|--------|-------|---------|---------|-----------------|
| 1.1.0         | 11.x   | 11.x   | 8.4+  | 6.x     | 9+      | 4.0.x           |
| 1.0.0         | 11.x   | 11.x   | 8.4+  | 6.x     | 9+      | 4.0.x           |
| 2.0.0 _(future)_ | 12.x | 12.x  | TBD   | TBD     | TBD     | 5.0.x           |

## Branch Strategy

Each major Drupal version has its own branch:

- `11.x` — Drupal 11.x support (current stable)
- `12.x` — Drupal 12.x support (created when Drupal 12 ships)
- `main` — always points to the latest stable branch

Install a specific version by checking out the corresponding branch:

```bash
# Drupal 11.x
git clone -b 11.x https://github.com/ablerz/claude-skill-drupal-module \
  .claude/skills/custom-drupal-module

# Or via Composer (Drupal projects)
composer require ablerz/claude-skill-drupal-module:dev-11.x
```

## Upgrading

When Drupal 12 ships:
1. Create branch `12.x` from `11.x`
2. Update all version strings: `drupal_version`, `api_reference`, `breaking_changes` URLs, `examples_branch`
3. Update reference files for any changed or removed APIs
4. Bump `skill_version` and `last_updated` in SKILL.md frontmatter
5. Add entry to `CHANGELOG.md` and `VERSIONS.md`
