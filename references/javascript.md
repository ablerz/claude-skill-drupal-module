# JavaScript

Drupal's JavaScript layer is built around three concepts: **libraries** (declared in YAML, attached to render arrays), **behaviors** (the lifecycle hook for module JS), and **drupalSettings** (PHP-to-JS data passing). Drupal 10+ uses native ES modules and removed the jQuery dependency from core; new code should target modern browsers and avoid jQuery unless a contrib dependency requires it.

See `render-theming.md` for library attachment in render arrays. This file covers the JS API itself.

## Libraries

Libraries declare CSS and JS assets, their dependencies, and load order.

### Define a Library

`my_module.libraries.yml`:

```yaml
admin:
  version: 1.x
  css:
    theme:
      css/admin.css: {}
  js:
    js/admin.js: {}
  dependencies:
    - core/drupal
    - core/once
    - core/drupalSettings

picker:
  version: 1.x
  js:
    js/picker.js: { attributes: { type: module } }
  dependencies:
    - my_module/admin
```

### Library Options

```yaml
my-library:
  js:
    # Standard async-loaded script
    js/main.js: {}

    # ES module
    js/component.js: { attributes: { type: module } }

    # External CDN script
    https://cdn.example.com/lib.js: { type: external, minified: true }

    # Header-loaded (rare — slows page rendering)
    js/critical.js: { preprocess: false, scope: header }

    # No preprocess (don't aggregate)
    js/debug.js: { preprocess: false }
```

### Attach a Library

In a render array (preferred):

```php
$build['#attached']['library'][] = 'my_module/admin';
```

In a hook:

```php
use Drupal\Core\Hook\Attribute\Hook;

#[Hook('preprocess_page')]
public function preprocessPage(array &$variables): void {
  if ($this->routeMatch->getRouteName() === 'my_module.dashboard') {
    $variables['#attached']['library'][] = 'my_module/admin';
  }
}
```

## Drupal Behaviors

Behaviors are the canonical way to run module JS. Drupal calls `attach()` on initial page load and after every AJAX response, and `detach()` before content is removed.

### Basic Behavior

`js/admin.js`:

```javascript
(function (Drupal, once) {
  'use strict';

  Drupal.behaviors.myModuleAdmin = {
    attach(context, settings) {
      once('my-module-admin', '.my-module-toggle', context).forEach((element) => {
        element.addEventListener('click', (event) => {
          event.preventDefault();
          element.classList.toggle('is-open');
        });
      });
    },

    detach(context, settings, trigger) {
      // Optional: clean up listeners, timers, observers.
      // `trigger` is one of: 'unload', 'move', 'serialize'.
    },
  };
})(Drupal, once);
```

### Why `once()`

`attach()` runs every time DOM is added (including via AJAX). Without `once()`, listeners get bound multiple times to the same element.

```javascript
// ❌ Wrong — duplicates listeners on AJAX-reloaded content
context.querySelectorAll('.btn').forEach((el) => {
  el.addEventListener('click', handler);
});

// ✅ Correct — each element initialized exactly once
once('my-module-init', '.btn', context).forEach((el) => {
  el.addEventListener('click', handler);
});
```

### ES Module Behavior

```javascript
// js/picker.js — declared with `type: module` in libraries.yml
import { ColorPicker } from './lib/color-picker.js';

((Drupal, once) => {
  Drupal.behaviors.myModulePicker = {
    attach(context) {
      once('my-module-picker', '[data-color-picker]', context).forEach((el) => {
        new ColorPicker(el);
      });
    },
  };
})(Drupal, once);
```

## drupalSettings (PHP → JS)

### Attach Settings from PHP

```php
$build['#attached']['library'][] = 'my_module/admin';
$build['#attached']['drupalSettings']['myModule'] = [
  'apiUrl' => $this->urlGenerator->generateFromRoute('my_module.api'),
  'currentUserId' => (int) $this->currentUser->id(),
  'options' => $config->get('options') ?? [],
];
```

### Read in JavaScript

```javascript
Drupal.behaviors.myModule = {
  attach(context, settings) {
    const apiUrl = settings.myModule.apiUrl;
    const userId = settings.myModule.currentUserId;
    // ...
  },
};
```

> **Never put secrets in `drupalSettings`** — it's serialized into HTML and visible to all users on the page.

## Translation in JavaScript

Translatable strings must be wrapped in `Drupal.t()` so the JS translation system can pick them up.

```javascript
// Simple
Drupal.t('Save changes');

// With placeholders
Drupal.t('Welcome, @name', { '@name': userName });

// HTML placeholder (escaped)
Drupal.t('Hello @name, you have <em>@count</em> messages', {
  '@name': userName,
  '@count': count,
});

// Plurals
Drupal.formatPlural(count, '1 item', '@count items');

// With context (for disambiguation)
Drupal.t('Open', {}, { context: 'verb' });
```

## AJAX

Drupal exposes a unified AJAX framework that returns a list of commands the client executes against the DOM.

### Trigger AJAX from a Form

In a form (see `form-api.md` for the full form patterns):

```php
$form['fetch'] = [
  '#type' => 'button',
  '#value' => $this->t('Refresh'),
  '#ajax' => [
    'callback' => '::ajaxCallback',
    'wrapper' => 'result-wrapper',
    'event' => 'click',
    'progress' => ['type' => 'throbber'],
  ],
];

$form['result'] = [
  '#type' => 'container',
  '#attributes' => ['id' => 'result-wrapper'],
];
```

```php
public function ajaxCallback(array &$form, FormStateInterface $form_state): array {
  return $form['result'];
}
```

### Trigger AJAX from a Link

Add the `use-ajax` class and a `data-dialog-type` attribute:

```php
$build['link'] = [
  '#type' => 'link',
  '#title' => $this->t('Open dialog'),
  '#url' => Url::fromRoute('my_module.modal'),
  '#attributes' => [
    'class' => ['use-ajax'],
    'data-dialog-type' => 'modal',
    'data-dialog-options' => json_encode(['width' => 600]),
  ],
];

$build['#attached']['library'][] = 'core/drupal.dialog.ajax';
```

### Custom AJAX Response

A controller can return AJAX commands directly:

```php
namespace Drupal\my_module\Controller;

use Drupal\Core\Ajax\AjaxResponse;
use Drupal\Core\Ajax\HtmlCommand;
use Drupal\Core\Ajax\InvokeCommand;
use Drupal\Core\Ajax\MessageCommand;
use Drupal\Core\Controller\ControllerBase;

class MyAjaxController extends ControllerBase {

  public function refresh(): AjaxResponse {
    $response = new AjaxResponse();
    $response->addCommand(new HtmlCommand('#result', '<p>Refreshed.</p>'));
    $response->addCommand(new InvokeCommand('#status', 'addClass', ['is-active']));
    $response->addCommand(new MessageCommand($this->t('Done.'), NULL, ['type' => 'status']));
    return $response;
  }

}
```

### Common AJAX Commands

| Command | Purpose |
|---------|---------|
| `HtmlCommand` | Replace inner HTML of a selector |
| `ReplaceCommand` | Replace the matched element entirely |
| `AppendCommand` / `PrependCommand` | Insert HTML inside a selector |
| `BeforeCommand` / `AfterCommand` | Insert HTML around a selector |
| `RemoveCommand` | Remove the matched element |
| `InvokeCommand` | Call a jQuery method on a selector |
| `CssCommand` | Apply CSS properties |
| `MessageCommand` | Show a Drupal message |
| `OpenModalDialogCommand` | Open a modal dialog with a render array |
| `CloseDialogCommand` | Close a dialog |
| `RedirectCommand` | Redirect the browser |

### Custom AJAX Command

Define a command class:

```php
namespace Drupal\my_module\Ajax;

use Drupal\Core\Ajax\CommandInterface;

class HighlightCommand implements CommandInterface {

  public function __construct(
    private readonly string $selector,
    private readonly int $duration = 1000,
  ) {}

  public function render(): array {
    return [
      'command' => 'myModuleHighlight',
      'selector' => $this->selector,
      'duration' => $this->duration,
    ];
  }

}
```

Register the JS handler:

```javascript
((Drupal) => {
  Drupal.AjaxCommands.prototype.myModuleHighlight = (ajax, response) => {
    document.querySelectorAll(response.selector).forEach((el) => {
      el.classList.add('is-highlighted');
      setTimeout(() => el.classList.remove('is-highlighted'), response.duration);
    });
  };
})(Drupal);
```

## Drupal Messages from JS

```javascript
const messages = new Drupal.Message();
messages.add(Drupal.t('Saved successfully.'), { type: 'status' });
messages.add(Drupal.t('Could not connect.'), { type: 'error' });
messages.clear();
```

## Fetch / XHR Best Practices

Use the standard Fetch API for non-AJAX-framework requests. Always include the CSRF token for state-changing requests against Drupal endpoints:

```javascript
async function postData(url, payload) {
  const tokenResponse = await fetch(`${drupalSettings.path.baseUrl}session/token`);
  const csrfToken = await tokenResponse.text();

  const response = await fetch(url, {
    method: 'POST',
    credentials: 'same-origin',
    headers: {
      'Content-Type': 'application/json',
      'X-CSRF-Token': csrfToken,
    },
    body: JSON.stringify(payload),
  });

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }

  return response.json();
}
```

## Theme Functions in JS

Drupal exposes a theme system in JS for safe HTML construction:

```javascript
// Define a theme function
Drupal.theme.myModuleBadge = (label, type) =>
  `<span class="badge badge--${Drupal.checkPlain(type)}">${Drupal.checkPlain(label)}</span>`;

// Use it
const html = Drupal.theme('myModuleBadge', userInput, 'success');
element.insertAdjacentHTML('beforeend', html);
```

`Drupal.checkPlain()` is the JS equivalent of `Html::escape()` — always use it on data that may contain user input.

## Library Overrides and Extensions

### Replace a Core Asset

In `THEMENAME.info.yml`:

```yaml
libraries-override:
  core/drupal.dialog:
    js:
      misc/dialog/dialog.js: js/custom-dialog.js
```

### Add to an Existing Library

```yaml
libraries-extend:
  core/drupal.dialog:
    - my_module/dialog-enhancements
```

## Best Practices

1. **Always wrap behaviors in `once()`** — without it, AJAX-reloaded content double-binds.
2. **Use the `context` argument** in `attach()` — never `document` — so behaviors only re-process newly added DOM.
3. **Declare every dependency** in `libraries.yml` — never assume `core/drupal` or `core/once` is loaded.
4. **Pass data via `drupalSettings`**, not by parsing `data-*` attributes from rendered HTML, when the data originates in PHP.
5. **Never put secrets in `drupalSettings`** — it's visible client-side.
6. **Use `Drupal.t()` and `Drupal.formatPlural()`** for all user-facing strings.
7. **Use `Drupal.checkPlain()`** before inserting any user-supplied value into HTML.
8. **Prefer the AJAX framework** over hand-rolled fetch for state-changing actions — it gives you cache-tag-aware messages, dialogs, and progressive enhancement for free.
9. **Always include the CSRF token** when POST/PATCH/DELETE-ing to Drupal endpoints from JS.
10. **Avoid jQuery in new code** — Drupal 10+ has no jQuery dependency in core; use vanilla DOM APIs.
