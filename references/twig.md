# Twig Templating

`render-theming.md` covers the basics: variables, conditionals, loops, filters, attributes objects, libraries, drupalSettings. This file focuses on what a **module developer** typically reaches for next: registering templates, custom Twig extensions (functions/filters/tests), translation patterns, security, and debugging.

## Template Discovery

A module's `templates/` directory is registered automatically — no namespace setup needed. Theme hooks declared in `hook_theme()` look there first, then in the active theme.

```
my_module/
├── my_module.module
└── templates/
    ├── my-template.html.twig
    └── partials/
        └── header.html.twig
```

Reference partials by module namespace:

```twig
{% include '@my_module/partials/header.html.twig' %}
```

### Template Suggestions

Drupal looks for the most specific template first. From `hook_theme_suggestions_HOOK()` (see `render-theming.md`), each suggestion adds a candidate filename derived by replacing `_` with `-`:

```
node--article--promoted.html.twig   ← most specific
node--article.html.twig
node.html.twig                       ← fallback
```

## Translation in Twig

### `|t` Filter

```twig
{{ 'Save'|t }}

{# With placeholders — @ escapes, % wraps in <em>, ! is raw (avoid) #}
{{ 'Hello @name'|t({'@name': name}) }}
{{ 'Posted by %author'|t({'%author': author}) }}

{# With context (for translator disambiguation) #}
{{ 'Open'|t({}, {'context': 'verb'}) }}
```

### `{% trans %}` Block

For multi-line strings or strings with embedded HTML:

```twig
{% trans %}
  <p>Welcome, {{ user.name }}.</p>
  <p>You have {{ count }} new messages.</p>
{% endtrans %}
```

### Plural

```twig
{% trans %}
  1 item
{% plural count %}
  {{ count }} items
{% endtrans %}
```

> **Don't use raw `t()` in Twig** — use the `|t` filter or `{% trans %}` block. Both feed the translation extraction pipeline.

## Security in Templates

Twig auto-escaping is the primary XSS defence — see `security.md` for the full picture. The Drupal Twig sandbox additionally restricts which methods can be called.

### Auto-escaping

```twig
{# All of these are auto-escaped — SAFE #}
{{ user_input }}
{{ node.label }}
{{ form.title }}

{# DANGEROUS — only on values you have already sanitised in PHP #}
{{ trusted_html|raw }}
```

### Allowed Method Calls

The Drupal Twig sandbox only permits methods on a small allowlist by default (label, id, bundle, get, getString, value, …). Calling arbitrary methods from a template fails silently.

If you need richer access, expose data via `$variables` in a preprocess function rather than calling methods in the template.

### Render Arrays in Templates

`{{ build }}` invokes the renderer and produces escaped, cache-aware output. Prefer this over manual string assembly:

```twig
{# Render a render array — handles caching and security #}
{{ content }}

{# Render a single field — preserves field-level cacheability #}
{{ content.field_summary }}

{# Render but hide later #}
{{ content|without('field_summary') }}
```

## Custom Twig Functions, Filters, Tests

When a transformation can't be done cleanly in preprocess, register a Twig extension.

### Extension Class

`src/TwigExtension/MyModuleTwigExtension.php`:

```php
namespace Drupal\my_module\TwigExtension;

use Drupal\Component\Utility\Html;
use Drupal\Core\Datetime\DateFormatterInterface;
use Twig\Extension\AbstractExtension;
use Twig\TwigFilter;
use Twig\TwigFunction;
use Twig\TwigTest;

class MyModuleTwigExtension extends AbstractExtension {

  public function __construct(
    protected DateFormatterInterface $dateFormatter,
  ) {}

  public function getName(): string {
    return 'my_module.twig_extension';
  }

  public function getFunctions(): array {
    return [
      new TwigFunction('my_module_initials', $this->initials(...)),
    ];
  }

  public function getFilters(): array {
    return [
      new TwigFilter('relative_date', $this->relativeDate(...)),
      new TwigFilter('slugify', $this->slugify(...)),
    ];
  }

  public function getTests(): array {
    return [
      new TwigTest('promoted', fn($node) => $node?->isPromoted() === TRUE),
    ];
  }

  public function initials(?string $name): string {
    if ($name === NULL || $name === '') {
      return '';
    }
    $parts = preg_split('/\s+/', trim($name)) ?: [];
    $initials = array_map(static fn(string $p) => mb_substr($p, 0, 1), $parts);
    return strtoupper(implode('', array_slice($initials, 0, 2)));
  }

  public function relativeDate(int|string|\DateTimeInterface $value): string {
    $timestamp = match (TRUE) {
      $value instanceof \DateTimeInterface => $value->getTimestamp(),
      is_numeric($value) => (int) $value,
      default => strtotime((string) $value) ?: 0,
    };

    return $this->dateFormatter->formatTimeDiffSince($timestamp);
  }

  public function slugify(?string $value): string {
    return Html::cleanCssIdentifier(mb_strtolower($value ?? ''));
  }

}
```

### Service Registration

`my_module.services.yml`:

```yaml
services:
  my_module.twig_extension:
    class: Drupal\my_module\TwigExtension\MyModuleTwigExtension
    arguments: ['@date.formatter']
    tags:
      - { name: twig.extension }
```

### Use in Templates

```twig
{# Function #}
<span class="avatar">{{ my_module_initials(user.displayName) }}</span>

{# Filter #}
<time datetime="{{ node.created.value|date('c') }}">
  {{ node.created.value|relative_date }} ago
</time>

<a href="/category/{{ term.label|slugify }}">{{ term.label }}</a>

{# Test #}
{% if node is promoted %}
  <span class="promoted-badge">{{ 'Featured'|t }}</span>
{% endif %}
```

### Marking Output as Safe

If your filter/function deliberately returns markup that should not be re-escaped, declare it:

```php
new TwigFunction('my_safe_html', $this->safeHtml(...), ['is_safe' => ['html']]);
```

Only use this when the implementation guarantees the output is already-escaped or trusted — otherwise you've created an XSS hole.

## Custom Twig Namespaces

Modules and themes get auto-registered namespaces (`@my_module`, `@my_theme`). To add a custom namespace pointing at an arbitrary path, use a service that implements `\Twig\Loader\FilesystemLoader::addPath()` — but in practice, prefer a module's templates directory and reference it via `@module_name`.

## Embedded Templates

### `{% embed %}` — Extend with Inline Overrides

`embed` combines `include` + `extends`: include a template but override its blocks inline.

```twig
{% embed '@my_module/card.html.twig' with { title: node.label } %}
  {% block body %}
    {{ content.field_summary }}
  {% endblock %}

  {% block footer %}
    <a href="{{ node.toUrl }}">{{ 'Read more'|t }}</a>
  {% endblock %}
{% endembed %}
```

### Macros

Reusable Twig snippets within a single template family:

```twig
{# templates/macros.html.twig #}
{% macro icon(name, size = 16) %}
  <svg class="icon icon--{{ name }}" width="{{ size }}" height="{{ size }}" aria-hidden="true">
    <use href="#icon-{{ name }}"></use>
  </svg>
{% endmacro %}
```

```twig
{% import '@my_module/macros.html.twig' as ui %}

{{ ui.icon('warning') }}
{{ ui.icon('check', 24) }}
```

## Cache Metadata in Templates

Templates inherit cacheability from the render array that produced them. To bubble extra cacheability up, set `#cache` on the build:

```php
$build = [
  '#theme' => 'my_template',
  '#some_value' => $value,
  '#cache' => [
    'tags' => ['node:' . $node->id()],
    'contexts' => ['user.permissions'],
    'max-age' => 600,
  ],
];
```

Calling `{{ content }}` or `{{ field }}` inside Twig automatically bubbles their own cache metadata — don't try to do it manually.

## Debugging

Enable Twig debug mode in `sites/default/services.yml` (typically only on local dev):

```yaml
parameters:
  twig.config:
    debug: true
    auto_reload: true
    cache: false
```

This adds HTML comments showing which template and suggestions are in use:

```html
<!-- THEME DEBUG -->
<!-- THEME HOOK: 'node' -->
<!-- FILE NAME SUGGESTIONS:
   * node--article--full.html.twig
   x node--article.html.twig
   * node.html.twig
-->
<!-- BEGIN OUTPUT from 'modules/custom/my_module/templates/node--article.html.twig' -->
```

### `{{ dump() }}` and `{{ debug() }}`

```twig
{{ dump(node) }}
{{ dump() }}        {# all variables in scope #}
```

`dump()` requires the Devel module to be enabled and `debug: true` in the Twig config. In production, leaving these calls in templates is a no-op but still considered a smell — strip them before merging.

### Clearing Twig Cache

```bash
ddev drush cache:rebuild
# Or only Twig:
ddev drush twig:debug      # Toggle debug mode
ddev drush twig:compile    # Recompile templates
```

## Working with Render Element Children

```twig
{# Iterate over children #}
{% for key, child in element if key|first != '#' %}
  {{ child }}
{% endfor %}

{# Drupal's helper does the same #}
{{ element|children }}
```

## Best Practices

1. **All translatable text uses `|t` or `{% trans %}`** — never raw strings.
2. **Never use `|raw`** on user-supplied content — only on values you have explicitly sanitised in PHP.
3. **Push logic into preprocess**, not into templates — templates should be markup with simple substitution.
4. **Render render arrays** with `{{ var }}`, never serialize them with `dump()` or coerce to strings — that breaks caching.
5. **Use `is_safe` cautiously** when registering Twig filters/functions — only when output is provably escape-free.
6. **Inject services into Twig extensions** via the constructor — never call `\Drupal::service()`.
7. **Add cache metadata at the render-array level**, not in Twig — templates inherit it automatically.
8. **Use `@module_name` namespaces** for cross-template includes; avoid hard-coded paths.
9. **Strip `dump()`/`debug()`** before commit — they're for local debugging only.
10. **Disable Twig debug in production** — it adds verbose comments to every rendered page and disables the compiled-template cache.
